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

Requires **Python 3.10+** and the [uv](https://docs.astral.sh/uv/) package manager.

```bash
# 1) create the virtual environment
uv venv

# 2) add core dependencies (updates pyproject.toml + uv.lock)
uv add sentence-transformers chromadb langchain-text-splitters \
       pandas matplotlib tiktoken pypdf ragas

# teammates then reproduce the exact environment with:
uv sync
```

## How to Run

```bash
# 1) run one baseline configuration end-to-end
uv run python src/pipeline.py --strategy fixed --size 512 --overlap 0 --k 5

# 2) run the full experiment sweep (writes results/results.csv)
uv run python src/sweep.py

# 3) build the comparison table and figures
uv run python src/metrics.py --plot
```

> Exact command names may change as the code evolves — keep this section in sync
> so a grader can reproduce our numbers from a clean clone.

---

## Dataset

- A small **example dataset** (4 documents, 12 questions with gold evidence) is
  included to demonstrate the format.
- The **full dataset** is a coherent corpus of ~50-200 documents with ~40-60
  hand-labeled questions. See the report for the source and preprocessing.
- Each `questions.csv` row pairs a question with the **exact gold passage** that
  answers it, enabling objective Recall@K scoring.

---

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

Built with open-source tools (sentence-transformers, Chroma, LangChain,
LlamaIndex). All external code, datasets, models, and papers are cited in the
report. This work is submitted for CSE505, Summer 2026.
