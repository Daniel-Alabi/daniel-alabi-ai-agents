# Minimal RAG pipeline

A complete Retrieval-Augmented Generation pipeline in one readable file,
hand-rolled (no LangChain / FAISS) so every stage is visible.

## Run retrieval locally

From the repository root, use a Python virtual environment and run:

```bash
python -m pip install numpy sentence-transformers
python minimal_rag.py
```

The first run downloads the `all-MiniLM-L6-v2` embedding model. Leave `ANTHROPIC_API_KEY` unset to print the ranked chunks and the source-labeled context for each of the three built-in questions. The first question asks how efficient solar panels are and what happens at night. Look for the `solar` source and compare its passage with the question.

For generated answers, install the optional client with `python -m pip install anthropic`, set `ANTHROPIC_API_KEY` in your environment, and rerun the script. This mode sends the question and retrieved text to the model API.

## The pattern
**Indexing (once):** documents -> chunk -> embed -> store
**Query (per question):** question -> embed -> retrieve top-k -> augment prompt -> generate

## Where to grow it
| Stage | Here (learning) | Production swap |
|------|------|------|
| Chunking | char windows + overlap | token-aware splitter |
| Embedding | local MiniLM (384d) | larger / API embeddings |
| Vector store | numpy cosine, brute force | FAISS · Chroma · pgvector |
| Retrieval | top-k cosine | + reranker, hybrid BM25, metadata filters |
| Generation | Claude, context-only prompt | + streaming, citations, eval harness |
