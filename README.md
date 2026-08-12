# RAG Chunking Benchmark

**Document Chunking as a Database Physical-Design Decision**

CSE505 Database Systems · Summer 2026 · East West University
Term Project 11 · Instructor: Dr. Nafis Sadeq

| # | Full Name | Student ID |
|---|-----------|------------|
| 1 | Alif Bin Hossain | 2026-2-96-006 |
| 2 | Md. Didarul Alam | 2026-2-96-005 |
| 3 | Gulsan Ara Sumi | 2026-2-96-019 |

---

## What this is

Before a RAG system can retrieve anything, documents must be split into chunks. We treat that
split as a **physical database design decision** — like choosing a page size or index granularity —
and measure its effect on both retrieval quality and physical cost.

**Research question:** which chunking strategy offers the best trade-off among evidence coverage,
redundancy, storage and retrieval latency for a fixed RAG setup?

**Varied (60 configurations):**

| Factor | Values |
|---|---|
| Strategy | `fixed`, `recursive`, `sentence`, `paragraph`, `heading` |
| Chunk size | 128, 256, 512, 1024 **characters** |
| Overlap | 0%, 15%, 30% of chunk size |

**Held fixed:** embedding model (`all-MiniLM-L6-v2`), `TOP_K = 5`, ChromaDB with cosine similarity,
`PyPDFLoader`, hit threshold 0.60, seed 42, corpus and question set.

**Retrieval only.** There is no generation stage; the study stops at retrieval so that answer
quality cannot confound the chunking comparison.

## Key results

| Chunk size | Mean Recall@5 | Mean vectors |
|---|---|---|
| 128 | 0.779 | 842 |
| 256 | 0.900 | 384 |
| **512** | **0.936** | **199** |
| 1024 | 0.931 | 107 |

- Chunk size dominates; 512 characters is best on this corpus. Best single configuration:
  `recursive / 512 / 30% overlap` → **Recall@5 = 0.979**.
- Moving 128 → 512 improves recall *and* shrinks the index roughly four-fold.
- Splitting strategy changes results by about one question; overlap gave no measurable benefit.
- Error analysis: most failures are *ranking* failures — small chunks strip answers of identifying
  context, large chunks dilute them.

## Setup

Requires Python 3.10+ and [uv](https://docs.astral.sh/uv/).

```bash
uv sync                    # reproduce the exact environment from uv.lock
uv add pandas matplotlib   # needed for 03_analysis.ipynb
```

Notebooks are run in VS Code (the Jupyter extension drives `ipykernel` directly).

## How to run

| Notebook | Purpose |
|---|---|
| `00_reset.ipynb` | *(optional)* clear `results/` so everything recomputes. Dry-run by default. |
| `01_baseline.ipynb` | one configuration end-to-end; produces the first Recall@5 |
| `02_sweep.ipynb` | all 60 configurations; appends one row per run. Resume-safe. |
| `03_analysis.ipynb` | comparison tables, figures, error analysis |

Run `02` then `03`. Reset first only if a held-fixed control changed — otherwise the sweep skips
configurations already recorded and stale rows survive.

## Layout

```
data/corpus/          4 EWU policy documents (39 pages)
data/questions.csv    48 questions, each with its gold passage
notebooks/            00_reset → 01_baseline → 02_sweep → 03_analysis
results/              results.csv, per-question records, tables, figures/
src/rag_chunking_benchmark/
```

## Dataset

`questions.csv` is the hand-built answer key that makes Recall@K objective:

| Column | Meaning |
|---|---|
| `id` | question number |
| `question` | the query sent to the retriever |
| `answer_short` | short factual answer |
| `gold_doc` | corpus document containing the answer |
| `gold_passage` | the **exact** passage that answers it |

Every `gold_passage` was verified to appear verbatim in its `gold_doc` before any experiment ran.
Matching during evaluation is done on normalised text (lower-cased, whitespace collapsed,
quotes/dashes straightened), since PDF extraction alters spacing.

## Results files

`results/results.csv` — one row per configuration:
`recall_at_k`, `n_chunks`, `avg_chunk_chars`, `chunking_s`, `embedding_s`, `indexing_s`,
`ingestion_s`, `p50_ms`, `p95_ms`, `index_mb`, `redundancy`.

`results/records_<strategy>_<size>_<overlap>.json` — per-question hit/miss records, used for the
error analysis.

## Environment

Experiments were run on an AMD Ryzen 5 5600G with 16 GB RAM under Windows, Python 3.14, CPU only.
Latency figures should be read as relative comparisons rather than absolute performance.

## References

- Lewis et al. (2020), *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks* — https://arxiv.org/abs/2005.11401
- Qu, Tu & Bao (2024), *Is Semantic Chunking Worth the Computational Cost?* — https://arxiv.org/abs/2410.13070
- Chroma (2024), *Evaluating Chunking Strategies for Retrieval* — https://research.trychroma.com/evaluating-chunking

Full reference list in the paper.
