# RAG Chunking Benchmark

**Document Chunking as a Database Physical-Design Decision**

> CSE505 — Database Systems · Summer 2026 · Term Project (Project 11)
> Department of Computer Science and Engineering, East West University
> Instructor: Dr. Nafis Sadeq, Assistant Professor, Dept. of CSE

---

## Group Members

| #   | Full Name        | Student ID    |
| --- | ---------------- | ------------- |
| 1   | Alif Bin Hossain | 2026-2-96-006 |
| 2   | Md. Didarul Alam | 2026-2-96-005 |
| 3   | Gulsan Ara Sumi  | 2026-2-96-019 |

---

## Overview

This project studies **document chunking** — the way source documents are split
into smaller pieces before being embedded and indexed for retrieval-augmented
generation (RAG). We treat chunking as a **physical-design decision**: like
choosing a page/block size or index granularity in a classical database, it
trades storage and query latency against how reliably the correct evidence can
be retrieved. We compare several chunking strategies on an identical corpus and
question set, and report the resulting coverage-versus-cost trade-off.

### Research Question

> Which document-chunking strategy offers the best trade-off among evidence
> coverage, redundancy, storage, and retrieval latency for a fixed RAG setup?

### What we compare

- **Strategies:** fixed-token (baseline), recursive, sentence-based,
  paragraph-based, sliding-window (with overlap); optionally semantic and
  parent-child.
- **Knobs (sensitivity analysis):** chunk size {128, 256, 512, 1024} tokens and
  overlap {0%, 15%, 30%}.
- **Held fixed (controlled experiment):** embedding model, retrieval depth K,
  vector store, and the question set.

### Metrics

Evidence **Recall@K** (headline), number of chunks/vectors, index storage,
ingestion time, retrieval latency (p50/p95), and redundancy. Optional end-to-end
answer accuracy via a fixed generator.

---

## Setup

Requires **Python 3.14** (pinned in `.python-version`) and the
[uv](https://docs.astral.sh/uv/) package manager.

```bash
# reproduce the exact environment from the committed lockfile
uv sync
```

`uv sync` creates `.venv` and installs the pinned versions from `uv.lock`, so
every teammate and the grader get an identical environment. To add a dependency,
use `uv add <package>` (this updates both `pyproject.toml` and `uv.lock`) rather
than `pip install`, and commit the updated lockfile.

### API key

Answer generation uses Groq via `langchain-groq`. Create a `.env` file in the
repository root (it is gitignored — never commit it):

```
GROQ_API_KEY=<your key>
```

Retrieval-only experiments (Recall@K and the cost metrics) run entirely locally
with `sentence-transformers`, so the key is only needed for the optional
end-to-end answer-accuracy metric.

### Dependencies

| Purpose        | Package                                     |
| -------------- | ------------------------------------------- |
| Chunking       | `langchain`, `langchain-core`               |
| PDF extraction | `pypdf`, `pymupdf`                          |
| Embeddings     | `sentence-transformers` (local)             |
| Vector store   | `chromadb`, `faiss-cpu`                     |
| Generation     | `langchain-groq`                            |
| Config         | `python-dotenv`                             |

Two vector stores and two PDF parsers are installed for exploration, but the
measured runs fix **one of each** — see [Experimental protocol](#experimental-protocol).

---

## Project layout

The package uses the standard src layout and is built with the `uv_build`
backend, so all importable code lives under `src/rag_chunking_benchmark/`:

```
notebooks/                     # the experiment pipeline (01 -> 02 -> 03)
data/corpus/                   # 4 EWU policy documents
data/questions.csv             # 48 questions with gold evidence
results/                       # results.csv + per-question records + figures
src/rag_chunking_benchmark/    # package (importable, installed by uv sync)
report/                        # IEEE/ACM final report           (planned)
```

## How to Run

The experiment runs as a sequence of notebooks in `notebooks/`. Run them in order:

```bash
uv run jupyter lab          # or open the notebooks in VS Code
```

| Notebook | What it does | Output |
|---|---|---|
| `00_reset.ipynb` | *(optional)* clears `results/` so everything is recomputed under current settings. Dry-run by default. | archived previous run |
| `01_baseline.ipynb` | One configuration end-to-end: ingest -> chunk -> embed -> index -> retrieve -> score. Produces the first honest Recall@K. | one row in `results/results.csv` |
| `02_sweep.ipynb` | Wraps the baseline in `run_config()` and sweeps every strategy x chunk size x overlap. Resume-safe. | one row per configuration |
| `03_analysis.ipynb` | Comparison table, coverage-vs-cost trade-off figure, sensitivity plots, error analysis. *(next)* | figures + tables for the report |

Analysis notebooks additionally require:

```bash
uv add pandas matplotlib
```

## Dataset

The corpus is a coherent set of **real East West University student-policy documents**, cleaned and
structured from the original sources (the scanned harassment policy was re-OCR'd at 300 DPI).

```
data/
├── corpus/                                       # 4 documents, 39 pages total
│   ├── disciplinary-code-for-students-2011.pdf   # 26 pages
│   ├── sexual-harassment-prevention-policy.pdf   #  9 pages
│   ├── graduate-programs-instructions.pdf        #  3 pages
│   └── examination-code-of-conduct.pdf           #  1 page
└── questions.csv                                 # 48 questions with gold evidence
```

`questions.csv` is the hand-built answer key that makes Recall@K objective:

| Column | Meaning |
|---|---|
| `id` | unique row number |
| `question` | the query sent to the retriever |
| `answer_short` | the short factual answer (optional answer-accuracy check) |
| `gold_doc` | which corpus document contains the answer |
| `gold_passage` | the **exact** passage that answers the question |

Every `gold_passage` was verified to appear verbatim in its `gold_doc`. Matching during evaluation
is done on normalized text (lowercased, whitespace collapsed, quotes/dashes straightened), because
PDF extraction alters spacing and punctuation.

## Results

Each run appends one row to `results/results.csv` with both quality and cost metrics:

`recall_at_k` · `n_chunks` · `avg_chunk_chars` · `chunking_s` · `embedding_s` · `indexing_s` ·
`ingestion_s` · `p50_ms` · `p95_ms` · `index_mb` · `redundancy`

Per-question outcomes are saved as `results/records_<strategy>_<size>_<overlap>.json` so the error
analysis is reproducible.

### Recomputing from scratch

The sweep is resume-safe, so it skips configurations already present in `results.csv`. To force a
full recompute (e.g. after changing a held-fixed control such as the embedding model, `TOP_K` or
`HIT_THRESHOLD`), run **`notebooks/00_reset.ipynb`**.

It defaults to a **dry run** — it lists what would be removed and changes nothing. Set
`RESET_RESULTS = True` to apply. Files are archived to `results/_archive/<timestamp>/` rather than
deleted, and `restore_archive()` in the same notebook undoes a reset.

## Deliverables

- **Source code:** this repository.
- **Final report:** `report/` — IEEE/ACM double-column, 4-5 pages. (submitted via Google Classroom)
- **Presentation:** recorded talk uploaded to the course YouTube playlist. (link: `<add link>`)

---

## Key References

- Lewis et al. (2020), _Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks_ — https://arxiv.org/abs/2005.11401
- Qu, Tu & Bao (2024), _Is Semantic Chunking Worth the Computational Cost?_ — https://arxiv.org/abs/2410.13070
- Chroma (2024), _Evaluating Chunking Strategies for Retrieval_ — https://research.trychroma.com/evaluating-chunking
- Gao et al. (2023), _RAG for Large Language Models: A Survey_ — https://arxiv.org/abs/2312.10997

_(Full reference list in the report and in the literature-survey document.)_

---

## Acknowledgements & Academic Integrity

Built with open-source tools (sentence-transformers, Chroma, FAISS, LangChain).
All external code, datasets, models, and papers are cited in the report. This
work is submitted for CSE505, Summer 2026.
