# RINGKAS — Public Technical Showcase

**Live Product:** [https://ringkasdata.com](https://ringkasdata.com) *(Public landing, verified example answers, and 99-publication catalog; login required for custom queries)*  
**Codebase Status:** Private repository · Active production platform  
**Role:** Product Owner, Evaluation & QA Lead, Specification-Driven Engineering (`Haikal Thoriq Athaya`)

> **Affiliation Disclaimer:** RINGKAS is an independent technical project built over publicly released official publications and APIs from Badan Pusat Statistik (BPS / Statistics Indonesia). It is **not** an official BPS product or service.

---

## Live Product Preview

<p align="center">
  <img src="assets/ringkas-landing.png" alt="RINGKAS live landing page showing verified BPS answer preview and PDF page citation (Halaman 97 Tabel 45)" width="100%">
</p>
<p align="center"><sub><strong>Landing & Citation Inspector</strong> (<a href="https://ringkasdata.com">ringkasdata.com</a>) — Interactive preview with <em>Jawaban dengan bukti</em> vs. <em>Saat data tidak tersedia</em> (abstention) toggle and exact PDF table/page trace.</sub></p>

<p align="center">
  <img src="assets/ringkas-verified-citation.png" alt="RINGKAS public verified answer example for TPT DKI Jakarta Mei 2026 with page-level BPS citations" width="100%">
</p>
<p align="center"><sub><strong>Public Verified Example (No Login Required)</strong> — Claim-by-claim grounding to <em>Berita Resmi Statistik Provinsi DKI Jakarta Agustus 2026 — Halaman 109</em>.</sub></p>

---

## Problem

Official Indonesian statistical publications (BPS PDFs) combine multi-page hierarchical tables, merged headers, unit multipliers (e.g., thousands, percentages, index points), and narrative notes. Generic RAG pipelines frequently hallucinate figures, mix regional scopes (e.g., Kota vs. Kabupaten), confuse total vs. per-capita growth, or fail to abstain when a publication does not contain the requested data.

## Solution

**RINGKAS** is a bilingual (Indonesian / English) citation-first Q&A system over official BPS statistics:
- Combines **national BPS Web API** dynamic tables with a **verified archive of 99 official BPS Provinsi DKI Jakarta PDF publications** (released through 26 October 2026 under ratified corpus policy `v2`).
- Grounds every reported figure to its exact **BPS Web API table or physical PDF page / table provenance**.
- Enforces **explicit refusal / abstention** when verified supporting evidence is unavailable rather than extrapolating or fabricating numbers.
- Maintains **owner-scoped multi-topic conversation memory** (`chat_topic_memories` in PostgreSQL) for follow-up queries without storing scalar numbers as ground truth.

Public verified examples (open without login on [ringkasdata.com](https://ringkasdata.com)):
- *Tingkat Pengangguran Terbuka (TPT) DKI Jakarta Mei 2026* by gender & education
- *Persentase Penduduk Miskin DKI Jakarta Maret 2026 vs. Maret 2025*
- *Umur Harapan Hidup (UHH) DKI Jakarta 2024* via official BPS Web API (`Hasil Long Form SP2020`)

---

## High-Level Architecture

```mermaid
flowchart TD
    PDF[Official BPS PDF Archive<br/>99 DKI Jakarta PDFs, v2 freeze] --> DOC[Docling TableFormer Accurate<br/>PDF & Table Extraction]
    DOC --> CHUNK[Structure-Aware Chunking<br/>& Atomic Fact Indexing]
    CHUNK --> QDR[(Qdrant Vector Store)]
    DOC --> PG[(PostgreSQL<br/>Corpus Releases, Provenance & Chat Memory)]
    API[National BPS Web API] --> ROUTE

    USER[User Question ID / EN] --> MEM[Multi-Topic Conversation Memory<br/>Sticky Region / Period / Source Guard]
    MEM --> ROUTE{Query Router &<br/>Clarification Gate}
    ROUTE -->|Ambiguous Region / Period| CLARIFY[Ask Targeted Clarification]
    ROUTE -->|Dynamic National Series| API
    ROUTE -->|Publication Evidence| QDR
    QDR --> VERIFY[Grounding & Citation Verifier]
    API --> VERIFY
    PG --> VERIFY
    VERIFY -->|Evidence Verified| ANS[Grounded Answer +<br/>Exact Page / Table Citations]
    VERIFY -->|Insufficient Evidence| REFUSE[Explicit Abstention / Refusal]
```

**Production Stack:** React · TypeScript · Vite · FastAPI · Haystack · Docling Accurate · Qdrant · PostgreSQL · Garage · Docker Compose · Caddy.

See [docs/architecture.md](docs/architecture.md) for component boundaries, corpus immutability rules, and conversation-memory isolation design.

---

## Controlled Benchmarks & Engineering Evidence

All retrieval, parsing, and embedding benchmarks were executed under frozen datasets, pinned model revisions, and checksummed manifests without post-hoc silent edits to failed or ambiguous cases.

| Study | Scope & Controls | Key Verified Observations | Explicit Limits |
| :--- | :--- | :--- | :--- |
| **PDF Parsing Benchmark** | 4 parser families attempted (`P1`, `P3` completed) on a 40-page BPS PDF (`753` verified numeric references, 4-core CPU) | **`P1` (Docling TableFormer ACCURATE):** `99.47%` numeric/row-column accuracy, `100.00%` table recall & exact row/column counts, `95.22%` verified full relationships (`n=251`), `323.96 s` warm median (`n=5`, `2.57 GiB` peak RSS) | Partial completion across all 4 attempted families; single-document provisional result; hardware differs from production VPS |
| **Five-Method Chunking (`A–E`)** | Frozen CPU `BAAI/bge-m3` control, no reranker/LLM; `43` cases (`35 VERIFIED`, `8 AMBIGUOUS` preserved) | **`A` (Recursive):** highest aggregate `Recall@5` (`0.771`, `27/35`), `MRR` (`0.6095`), `nDCG@10` (`0.6861`) at lowest indexing cost (`384 s`). **`E` (Hybrid+Table-Aware):** highest `Recall@1` (`0.514`) & table `MRR` (`0.7468`, `+0.1713` vs `B`) | `E` exhibited mixed-chunk loss on `N34`/`N35`; measures evidence retrieval, not generated-answer factual accuracy |
| **Adaptive + Atomic Facts & External Validation (Benchmark III)** | Frozen `B2` vs `B3` evaluated on **180 held-out questions across 6 official BPS publications** (`147` verified positives + `30` negative/ambiguous tests; zero post-hoc repair) | Pre-retrieval frozen evaluation with closed-corpus abstention testing separated from positive recall denominators | Marked `PARTIAL` on offline timing due to an external host scheduler-period change (`400k/100k` → `800k/200k`); no uncontrolled speed winner declared |

Full methodology, configurations, and confounders: [docs/evaluation.md](docs/evaluation.md).

---

## Live QA & Release Discipline

As of **26 December 2026** (private repository telemetry):
- **197 of 202 tracked issues closed** (`97.5%` closure rate) across **262 merged pull requests**.
- **Double-reproduction QA gate:** Issues are filed only after reproducible verification against primary BPS source PDFs/APIs.
- **Data-quality corpus governance (`v1 → v2`):** Permanently excluded a 442-page directory PDF after pages 1–44 OCR parity diagnosis rather than silently backfilling an older publication (`100 → 99` DKI Jakarta corpus freeze, ratified 24 Nov 2026).
- **Production release verification (`PR #385`, Dec 2026):** PostgreSQL backup + migration verification (`0015_chat_topic_memory`), `5/5` healthy containers, `smoke.py` `9/9 PASS`, `golden_queries_monitor.py` `11/11 PASS`.

See sanitized defect examples and QA methodology in [docs/qa-log.md](docs/qa-log.md) and honest agent-assisted workflow disclosure in [docs/ai-workflow.md](docs/ai-workflow.md).

---

## Repository Contents

- [docs/architecture.md](docs/architecture.md) — Sanitized system architecture, corpus immutability, and multi-topic memory guards
- [docs/evaluation.md](docs/evaluation.md) — Controlled benchmark protocols, results, and documented limitations
- [docs/qa-log.md](docs/qa-log.md) — Sanitized production QA log, defect classes, and corpus governance decisions
- [docs/ai-workflow.md](docs/ai-workflow.md) — Human ownership boundaries in specification-driven agentic engineering
- Related open-source academic research: [haikalthrq/RAG-Thesis](https://github.com/haikalthrq/RAG-Thesis)

*This showcase repository intentionally excludes proprietary source code, internal system prompts, infrastructure credentials, and private user data.*
