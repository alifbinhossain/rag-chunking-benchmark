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

- **Strategies (5):** `fixed` (structure-blind character blocks), `recursive`
  (hierarchical separators), `sentence` (sentence boundaries), `paragraph`
  (paragraph-first, with breaks restored after PDF extraction), `heading`
  (structure-aware: numbered clauses and ALL-CAPS headings).
  A *sliding window* is deliberately not a separate strategy — it is
  definitionally fixed-size chunking with non-zero overlap, which the overlap
  axis already covers.
- **Knobs (sensitivity analysis):** chunk size {128, 256, 512, 1024}
  **characters** and overlap {0%, 15%, 30%} of the chunk size.
- **Held fixed (controlled experiment):** embedding model
  (`all-MiniLM-L6-v2`), retrieval depth `TOP_K = 5`, vector store (ChromaDB,
  cosine), PDF parser (`PyPDFLoader`), hit threshold `0.60`, seed `42`, and the
  question set.

5 strategies x 4 sizes x 3 overlaps = **60 configurations**.

> **Note on units.** Chunk sizes are measured in **characters**, not tokens —
> the pipeline uses LangChain's `CharacterTextSplitter` /
> `RecursiveCharacterTextSplitter`, which count characters. The comparison stays
> valid because the unit is identical across every strategy; just don't read
> "512" as a token budget when writing the report.

### Metrics

Evidence **Recall@K** (headline), number of chunks/vectors, index storage,
ingestion time, retrieval latency (p50/p95), and redundancy.

### Scope: retrieval only

This project measures **retrieval**, and deliberately stops there. There is no
generation stage — no LLM answers questions, and **no API key of any kind is
required**. Recall@K is scored by matching retrieved chunks against
hand-labelled gold passages, so every number is reproducible offline and
deterministic.

That is a design decision, not a shortcut. Chunking is a physical-design
question about whether the right evidence can be found; putting a generator on
top would mix retrieval quality with the generator's own behaviour and make the
comparison harder to attribute, not easier.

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

There is **no `.env` file and no API key step** — `uv sync` is the whole setup.
Embeddings are computed locally by `sentence-transformers`.

### Dependencies

| Purpose            | Package                                                        |
| ------------------ | -------------------------------------------------------------- |
| Chunking           | `langchain-text-splitters`, `langchain`, `langchain-core`      |
| PDF extraction     | **`pypdf`** (via `langchain-community`'s `PyPDFLoader`)         |
| Embeddings         | `sentence-transformers` (local, no API needed)                  |
| Vector store       | **`chromadb`**                                                  |
| Metrics & figures  | `numpy`, `pandas`, `matplotlib`                                 |
| Notebooks          | `ipykernel` (VS Code Jupyter extension supplies the rest)       |
| Unused (exploration) | `faiss-cpu`, `pymupdf`                                        |

`faiss-cpu` and `pymupdf` are installed but **not used by the measured runs** —
the vector store and PDF parser are held fixed as control variables, so the
pipeline commits to ChromaDB and `PyPDFLoader`. Swapping either invalidates
comparison against previously recorded rows.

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

## How to Run — step by step

The experiment ships as four Jupyter notebooks in `notebooks/`. Everything below
runs **locally and offline** — there is nothing to configure beyond `uv sync`.

### Step 1 — Install

```bash
git clone <repo-url>
cd rag-chunking-benchmark
uv sync
```

`uv sync` builds `.venv` from `uv.lock`, so you get byte-identical package
versions. This downloads PyTorch, so expect a few minutes on first run.

### Step 2 — Open the notebooks in VS Code

We run the notebooks **inside VS Code** — not JupyterLab, not `jupyter notebook`
in a browser. Everyone on the team uses the same setup so screenshots, kernel
behaviour, and cell output all match.

1. Install the **Python** and **Jupyter** extensions (Microsoft) in VS Code.
2. Open this repository as a folder: **File → Open Folder…**
3. Open `notebooks/01_baseline.ipynb`.
4. Click **Select Kernel** (top right) → **Python Environments…** → choose the
   project's own environment:
   - Windows: `.venv\Scripts\python.exe`
   - macOS/Linux: `.venv/bin/python`

That interpreter is the one `uv sync` built, so it already has every dependency.
Picking a global Python instead is the single most common cause of
`ModuleNotFoundError` here.

> No `jupyter` server package is installed, and none is needed — the VS Code
> Jupyter extension talks to `ipykernel` directly. Don't run `uv run jupyter lab`;
> it isn't a dependency of this project.

### Step 3 — Run the notebooks in order

Click **Run All** in the notebook toolbar and let each one finish before moving
to the next. Every notebook is self-contained — it re-imports and re-defines
what it needs — so they can be run in separate sessions or on separate machines.

| # | Notebook | What it does | How long | Produces |
|---|---|---|---|---|
| 1 | `01_baseline.ipynb` | One configuration end-to-end (`fixed`, size 512, overlap 0): load PDFs → chunk → embed → index in Chroma → retrieve → score Recall@5. Start here to confirm the environment works. | under 1 min | 1 row in `results/results.csv` |
| 2 | `02_sweep.ipynb` | The actual experiment. Calls `sweep()` over all 5 strategies x 4 sizes x 3 overlaps. | ~5 min | 60 rows + `results/records_*.json` |
| 3 | `03_analysis.ipynb` | Reads `results.csv` and builds the comparison table, the coverage-vs-cost figure, sensitivity plots, and the error analysis. | seconds | `results/figures/*.png` + LaTeX tables |

Timings are from the committed run: 152.7 s of total ingestion across all 60
configurations (median 2.6 s each), plus scoring and latency measurement. Add
~10 s of import overhead per fresh kernel, and the one-time model download.

`00_reset.ipynb` is **not** part of the normal run — see
[Recomputing from scratch](#recomputing-from-scratch).

### Step 4 — Read the results

After step 3 you have:

- **`results/results.csv`** — one row per configuration, quality *and* cost
  metrics side by side. This is the raw table behind every claim in the report.
- **`results/figures/`** — `fig1_tradeoff.png` (the headline coverage-vs-cost
  plot), `fig2_size_sensitivity.png`, `fig4_grid.png`.
- **`results/records_<strategy>_<size>_<overlap>.json`** — per-question hit/miss
  detail, so any single number in the table can be traced back to the questions
  that produced it.
- The tables printed inside `03_analysis.ipynb`, already formatted for the
  report.

### Speed and interruption

- The sweep is **resume-safe**: it skips any configuration already present in
  `results.csv`. If you interrupt it (or your machine sleeps), just re-run the
  `sweep()` cell and it picks up where it stopped.
- Keep **one kernel alive** across notebooks where you can. `sentence-transformers`
  alone costs ~7 s to import, `torch` ~2 s, `chromadb` ~1 s; restarting the
  kernel pays that again each time.
- The first run downloads the `all-MiniLM-L6-v2` model (~90 MB) from Hugging
  Face and caches it. That step — and only that step — needs internet.

### Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `ModuleNotFoundError` | The notebook is on the wrong kernel. **Select Kernel → Python Environments…** and pick `.venv`, not a global Python. |
| **Select Kernel** offers no `.venv` | `uv sync` has not been run, or VS Code needs a reload: **Ctrl+Shift+P → Developer: Reload Window**. |
| First cell seems to hang | That is kernel startup (~2 s), not your code. `import os` is free. |
| `sweep()` prints "skipping" and finishes instantly | Everything is already computed. Run `00_reset.ipynb` to force a recompute. |
| Recall@K is 0.00 for every row | The corpus or `questions.csv` is missing or was moved — check `data/`. |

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
| `answer_short` | the short factual answer — kept for reference and for readers checking the labels by hand; **not** used in scoring |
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
