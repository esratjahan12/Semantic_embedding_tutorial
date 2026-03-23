# Part 9 Assignment Report

## Student

- Course project: Semantic Search + RAG assignment
- Notebook: `semantic_search_RAG_assignment.ipynb`

## Scope of Work

This report summarizes work completed for Part 9 tasks (Tasks 1-6) and key outcomes.

## Task 1: Experiment with Different Queries

Ran at least five questions:

1. What is machine learning and how does it relate to AI?
2. What is the difference between supervised and unsupervised learning?
3. How do transformers use attention in NLP?
4. What is semantic search and why use embeddings?
5. What is retrieval-augmented generation (RAG)?

For each query, the notebook prints top retrieved chunks, similarity scores, and an answer preview.

## Task 2: Analyze Retrieval Quality

- Retrieval was usually relevant in top-1/top-2.
- Similarity scores were generally sensible (high scores for direct concept matches).
- In some cases, rank-3 context was weaker, suggesting room for ranking and chunking improvements.

## Task 3: Improve the Prompt

Updated `create_rag_prompt(...)` to:

- Include numbered source blocks.
- Include similarity score for each source.
- Add explicit rules: use only provided sources, cite sources inline, and avoid unsupported claims.

## Task 4: Experiment with top_k

Tested `top_k` values: 1, 2, 3, 5.

- `top_k=1`: focused but may miss supporting context.
- `top_k=2` or `top_k=3`: best trade-off between relevance and completeness.
- `top_k=5`: richer context but can reduce focus and prompt compliance.

## Task 5: Error Handling

Enhanced `rag_query(...)` with robust handling for:

- Empty knowledge base.
- No retrieved chunks.
- Low similarity threshold (`min_similarity`) to avoid low-confidence generation.
- Ollama connection errors and timeouts.
- Empty model responses and generic generation failures.

## Task 6: Evaluation (Optional)

Implemented a lightweight evaluation loop:

- Defined 5 evaluation questions with expected keyword sets.
- Computed per-question keyword recall and an average score.
- Noted limitation: keyword overlap is a rough proxy and should be replaced or complemented by semantic evaluation metrics.

## Key Outcomes

- End-to-end RAG pipeline completed and tested.
- Prompt quality and answer grounding improved via source-based instructions.
- Reliability improved through explicit error paths and kernel/environment safeguards.
- Quantitative evaluation scaffold added for repeatable testing.

## Suggested Next Improvements

1. Add re-ranking to improve retrieval precision.
2. Tune chunking strategy and overlap.
3. Add semantic evaluation metrics (not only keyword overlap).
4. Add answer-format validator to enforce citations.

