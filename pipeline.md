# Notebook-LLM: Chunking, RAG & Generation Pipeline

## 1. Ingestion & Hierarchical Chunking
Handled by `RAGPipeline.ingestDocument()` in `src/service/rag_pipeline.ts` and `chunkFormattedBook()` in `src/lib/chunker.ts`:

1. **PDF Parsing**: `readAndFormatPdf()` parses the PDF into structured sections, extracting text, images, and Mermaid diagrams.
2. **Parent Chunks (Context Level)**: Each formatted section becomes a **Parent Chunk** (`IParentChunk`) containing the full section text, breadcrumb, and metadata (images, captions, diagram flags). Parents are stored in **MongoDB** (`mongoParentStore`).
3. **Child Chunks (Search Level)**:
   - **Text Children**: Each parent body is sliced into overlapping token-sized chunks (default `350` tokens with `60` overlap in `ingestDocument`). Each slice is prefixed with its section `breadcrumb` before embedding.
   - **Image Children**: Dedicated child chunks are also created for each image/figure using its caption or filename + page number.
4. **Vector Indexing**: Every child chunk is embedded using NVIDIA's embedding model (`"passage"` mode) and upserted into **Pinecone** (`PinconeStore`) with its `parentId` and `projectId` in metadata.

---

## 2. Hybrid RAG Retrieval
Handled by `RAGPipeline.hybrid_search()` in `src/service/rag_pipeline.ts`:

1. **Query Preparation**:
   - Generates a query vector using `generate_embedding(..., "NVIDIA", "query")`.
   - Extracts search keywords via `llmClient.get_keyword(query)` (with a regex word-split fallback).
2. **Parallel Search** (scoped by `projectId` if provided):
   - **Vector Search (Pinecone)**: Retrieves top `candidateLimit` (`max(topK * 3, 15)`) child chunks, then deduplicates by `parentId` to keep each parent's best rank.
   - **Keyword Search (MongoDB)**: Runs `searchKeywordsAnd()` against parent chunks.
3. **Reciprocal Rank Fusion (RRF)**: Combines vector and keyword rankings using `1 / (60 + rank + 1)` to score and select the top `topK` (default `5`) unique `parentId`s.
4. **Parent Hydration**: Fetches the full parent documents from MongoDB in strict RRF-ranked order.

---

## 3. Generation
Handled by `RAGPipeline.query()` in `src/service/rag_pipeline.ts`:

1. **Context Assembly**: Flattens the retrieved parent chunks into a single sources block (`flat_chunks(full_content)`) and deduplicates associated images (up to 5 image URLs).
2. **LLM Completion**: Calls `llmClient.generate_completion()` with the user query, the retrieved parent text sources, and up to 5 image URLs.
3. **Response**: Returns the generated `answer`, deduplicated `images`/`imageUrls`, and `sources` (with RRF scores, breadcrumbs, and text).
