# production-rag

> A production-grade RAG system built in public — retrieval, reranking, evaluation, and the cost/latency engineering that tutorials skip.

**Status:** 🚧 In active development. Follow along — each milestone ships with a write-up on what broke and why.

## Why this repo exists

Most RAG examples stop at "it answers questions in a demo." Production systems fail in ways demos never show: retrieval drift, lost-in-the-middle, hallucinated citations, token costs that 10x overnight. This repo builds a RAG system the way you'd build one for a real client — every architectural decision documented, every claim backed by an eval.

## Architecture

```
Documents → Chunking → Embeddings → Vector DB (pgvector)
                                        ↓
Query → Hybrid Search (BM25 + vector) → Cross-encoder Rerank → LLM → Answer
                     ↓                                            ↓
              Retrieval Evals                              Generation Evals
              (recall@k, precision@k)                      (faithfulness, correctness)
```

## Roadmap

- [ ] **M1 — Core pipeline:** chunking, embeddings, pgvector, baseline retrieval
- [ ] **M2 — Retrieval quality:** hybrid search (BM25 + vector), cross-encoder reranking
- [ ] **M3 — Timed rebuild:** full pipeline from scratch in under 3 hours (interview-condition test)
- [ ] **M4 — Eval harness:** retrieval metrics, faithfulness/correctness scoring, LLM-as-judge with documented failure modes
- [ ] **M5 — Production hardening:** streaming, semantic caching, cost tracking, guardrails
- [ ] **M6 — Benchmarks:** published numbers for every design decision (chunk size, rerank on/off, hybrid vs pure vector)

## Design decisions

Every non-obvious choice gets an entry in [`decisions/`](decisions/) — what was chosen, what was rejected, and the trade-off data behind it. If a decision has no data, it says so honestly.

## Stack

Python · FastAPI · pgvector · sentence-transformers · RAGAS · LangSmith/Phoenix for tracing

## Author

Naved Khan — Senior Generative AI Engineer. Built the complete AI system behind Determined People, an agentic executive-search platform (client product, pre-launch). [LinkedIn](https://www.linkedin.com/in/naved-khan-093167137/)
