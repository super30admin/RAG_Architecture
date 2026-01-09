# Week 11 — Day 3: RAG Architecture & Tradeoffs

## Goal
Understand Retrieval-Augmented Generation (RAG) as a **system**:
- data → chunks → embeddings → index → retrieval → context assembly → generation
- reason about **freshness, latency, cost, and quality** tradeoffs
- design evaluations that catch failure modes (missing context, hallucinations, stale knowledge)

This day is intentionally offline and uses a tiny toy knowledge base.

## Outcome
By the end you will be able to:
- Explain end-to-end RAG request flow (retrieval + generation)
- Compare chunking strategies (size/overlap) and their impact
- Implement a simple retrieval + context assembly pipeline
- Implement lightweight RAG evaluation (answer correctness + citation/attribution)
- Make architecture decisions given constraints (latency / cost / freshness)

## How to Start
Open:
- `ragarch_student_lab.ipynb`

Run top-to-bottom.

## Lab Rules
- Offline-only.
- Deterministic RNG.
- No hardcoded outputs.

## Out of Scope
- Building a full app (that’s Week 11 Day 4)
- ANN indexing details (Week 11 Day 2)
- Using real LLM APIs (we use a deterministic “mock generator”)

## Dataset + Why
A small “knowledge base” with:
- overlapping facts
- timestamps (freshness)
- some distractor text

This makes it easy to see how retrieval and context-window constraints create mistakes.

---

## Sections / Tasks

### 0 — RAG mental model
- Identify failure modes: missing retrieval, stale data, prompt injection, citation mismatch

### 1 — Chunking
- Implement chunking with overlap
- Compare chunk-size vs retrieval quality

### 2 — Retrieval
- Implement cosine similarity retrieval over TF-IDF embeddings
- Add freshness-aware scoring (penalize stale chunks)

### 3 — Context assembly
- Implement context packing under a token/character budget
- Ensure citations are preserved

### 4 — Generation + evaluation
- Use a deterministic “mock generator”
- Evaluate answer correctness + “groundedness” (did the answer cite the right chunk?)

---

## Checkpoint Questions
1. Why can increasing chunk size hurt retrieval?
2. What is the difference between **prefetching** and **retrieval-time** indexing?
3. How does freshness compete with relevance?
4. What metrics can you use beyond exact-match accuracy?

## Interview Angles / Gotchas
- Retrieval evaluation must be separated from generation quality.
- Grounding/citations can be gamed if you don’t check attribution.
- Context packing is a knapsack problem under a strict budget.

## Submission Expectations
- Completed notebook
- Reported at least 2 tradeoffs with evidence (metrics or qualitative examples)

## Stretch Problems
- Add a reranker (BM25 → rerank)
- Add “query rewrite” step
- Add prompt-injection defense (filter/strip untrusted sections)
