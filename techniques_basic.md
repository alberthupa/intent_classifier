Unique base techniques for first-step intent extraction (from init_ideas/*)

1) Direct LLM Prompting Classification (zero-/few-shot)
- Tech/Assets:
  - Hosted or local LLM API (e.g., OpenAI, Claude, Groq/Llama)
  - Prompt templates and output schema (continue | switch | none + topic_id)
  - Topic catalog with names and short descriptions; optional few-shot examples
- Init preprocessing:
  - Author clear topic descriptions; optionally 1–5 examples per topic and negatives for near-misses
  - Define strict output schema (JSON) and parsing
  - Decide how many recent turns to include (2–3) and truncation policy
- First agent node application:
  - Call LLM with: user text + limited history + topic list/descriptions (or subset)
  - Ask model to output one of: continuation (if consistent with prev_topic), a specific topic_id, or none (out-of-scope)

2) Embedding-Based Semantic Matching (Vector Search)
- Tech/Assets:
  - Embedding model (e.g., Sentence-BERT, text-embedding-3-large)
  - Vector DB or ANN index (FAISS, Qdrant, Weaviate, Pinecone, Chroma)
  - Similarity and thresholding logic
- Init preprocessing:
  - Create rich topic definitions (name + short_desc + synonyms/examples)
  - Compute and index topic embeddings; set similarity thresholds and continuation bias
  - Optionally cluster topics and compute centroids to stabilize matching
- First agent node application:
  - Embed current user message (optionally append last topic keywords or last turn)
  - ANN search for top-k topics; if top score ≥ threshold → candidate; else none
  - Check similarity to prev_topic to label continuation vs switch

3) Hybrid Retrieval + Cross-Encoder Re-Ranking
- Tech/Assets:
  - Hybrid recall: BM25/Lucene/Elasticsearch + dense vector index (HNSW)
  - Cross-encoder or NLI model for pairwise re-ranking (e.g., MS MARCO cross-encoder, DeBERTa NLI)
  - Calibration for thresholds
- Init preprocessing:
  - Build BM25 index over topic text; compute embeddings; configure hybrid retrieval
  - Select/fine-tune cross-encoder for topic–utterance relevance; set abstention thresholds
- First agent node application:
  - Retrieve 20–50 candidates via hybrid search
  - Re-rank with cross-encoder/NLI; pick top if above threshold; else none
  - Compare top vs prev_topic score/margin to assign continuation or switch

4) Retrieval-Augmented LLM Reasoning over Top-k (RAG Router)
- Tech/Assets:
  - Topic documents (name, description, examples, keywords, anti-examples)
  - Embeddings + vector search for top-k candidate retrieval
  - LLM for final reasoning over candidates
- Init preprocessing:
  - Author/normalize topic docs; embed and index them
  - Prepare LLM prompt template that presents user text, brief history, and retrieved candidates
- First agent node application:
  - Retrieve top-k topic docs for the user message
  - Ask LLM to choose best topic among candidates or return continuation/none using the provided context