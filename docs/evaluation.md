# Controlled Evaluation & Benchmark Methodology

RINGKAS separates **retrieval/parsing benchmarking** from **live end-to-end product QA**. Every benchmark study uses pinned artifacts, explicit checksums (`SHA256SUMS`), and preserved ambiguous/excluded cases.

## 1. Official PDF Parsing Benchmark

- **Objective:** Measure table structure fidelity, numeric cell preservation, provenance coverage, and CPU latency on dense Indonesian BPS statistical PDFs.
- **Dataset & Environment:** Single 40-page BPS publication (*Profil Pengangguran Provinsi DKI Jakarta Tahun 2021*, `753` verified local numeric references; `251` explicitly eligible full-relationship subset). Measured on 4 CPU cores (cgroup-enforced, 32 GiB RAM, no GPU).
- **Results (Completed Configurations `P1`, `P3`):**
  - **`P1` (Docling `2.141.0`, `TableFormer ACCURATE`, cell matching enabled, RapidOCR):**
    - Numeric / row-column accuracy: **`99.47%`**
    - Statistical table recall, exact numeric row count, exact column count: **`100.00%`**
    - Verified full statistical relationships: **`95.22%`** (`n=251`)
    - Cell provenance coverage: **`100.00%`** (point-containment trace check)
    - Warm median latency: **`323.96 s`** (`n=5`), peak RSS **`2.57 GiB`** (`P3` warm median `324.79 s`; `0.83 s` gap within run-to-run variance)
- **Documented Limits:** Execution status `PARTIAL` (2 of 4 attempted families completed); single-document benchmark; point-containment provenance is weaker than full bounding-box IoU; host CPU differs from production VPS.

## 2. Five-Method Chunking Benchmark (`A–E`)

- **Objective:** Compare chunking architectures strictly on **source evidence retrieval** under fixed parsing and embedding controls.
- **Frozen Controls:** Identical saved `DoclingDocument`, pinned `BAAI/bge-m3` (`5617a9f6...`, CPU FP32, 1024-dim normalized), 512-token cap, 64-token overlap, no reranker, no generative answer LLM.
- **Oracle Audit:** `43` original cases conservatively audited against source tables/text → **`35 VERIFIED`**, **`8 AMBIGUOUS`**. No ambiguous case was silently rewritten or dropped from per-query logs.
- **Configurations Tested:**
  - `A`: Page-scoped Recursive Token Chunking
  - `B`: Docling `HybridChunker`
  - `C`: Recursive Narrative + Table-Aware Row-Group (1 structured row per chunk)
  - `D`: Docling `HierarchicalChunker` (section-packed)
  - `E`: `HybridChunker` narrative + `Table-Aware` rows
- **Key Findings:**
  - **`A`** formed the observed quality–cost Pareto baseline on aggregate verified `Recall@5` (`0.771`, `27/35`), `MRR` (`0.6095`), `nDCG@10` (`0.6861`), and lowest indexing wall time (`384.0 s` / `1331.0 CPU s`).
  - **`E`** achieved highest `Recall@1` (`0.514`) and highest table `MRR` (`0.7468`, `+0.1713` vs. `B`), while **`D`** led narrative `Recall@5` (`0.692`).
  - **Honest Confound Disclosure:** `E` lost `N34`/`N35` source spans because its composition dropped `B` chunks tagged as tables even when they contained mixed narrative text. Consequently, `E` was **not** declared an unqualified winner.

## 3. Adaptive Structure-Aware + Atomic Statistical Facts (`B0–B3`) & Benchmark III

- **Follow-up Study (`B0–B3`):** Systematically ablated **Adaptive** structure handling (`OFF/ON`) and **Atomic Statistical Facts** exact lookup (`OFF/ON`) over the exact `E` baseline with pre-retrieval frozen routing rules (`Seed 20261022`), preserving pre-repair failure artifacts (`pre-repair/benchmark-results-v1.zip`).
- **External Validation (Benchmark III):**
  - Evaluated frozen `B2` vs. `B3` on **180 held-out questions across 6 official BPS publications** (`147` verified positive cases + `30` closed-corpus negative/ambiguous abstention tests; overall audit `159 VERIFIED`, `21 AMBIGUOUS`).
  - Zero post-hoc parser, chunker, or extractor edits were allowed after held-out failures.
  - **Honest Status (`PARTIAL`):** Although quality experiments and counterbalanced interactive latency passes completed cleanly, an uncontrolled host scheduler-period change (`400000/100000` → `800000/200000`) confounded offline ingestion timings—so **no offline speed winner was claimed**.

## 4. Relationship to Academic Thesis

This engineering benchmark suite extends earlier open academic research in [haikalthrq/RAG-Thesis](https://github.com/haikalthrq/RAG-Thesis) (30 QA pairs, 416 chunk annotations, Qwen3 + ChromaDB). Results from `RAG-Thesis` and `RINGKAS-Benchmark` are kept strictly separate and never mixed across studies.
