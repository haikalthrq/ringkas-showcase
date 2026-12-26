# Sanitized Production QA Log & Defect Taxonomy

RINGKAS operates under a **reproduce-first QA protocol**: defects observed on live [ringkasdata.com](https://ringkasdata.com) are checked directly against primary BPS PDFs/APIs, double-reproduced, and filed with deterministic acceptance criteria before any fix is merged.

**Repository QA Snapshot (26 December 2026):** `197 / 202` issues closed · `262` merged PRs.

## Representative Real Defect Classes Caught & Tracked

| Issue Ref | Status | Defect Class | Observed Behavior (Sanitized) | Engineering Impact / Resolution |
| :--- | :---: | :--- | :--- | :--- |
| `#491` | Open | **Metric Semantic Confusion** | Total PDRB growth queries could be answered using per-capita PDRB growth figures | Tightens strict indicator-dimension matching before answer acceptance |
| `#490` | Open | **Clarification Over-Triggering** | Hotel category already stated explicitly by user still triggered a redundant follow-up clarification (residual from `#477`) | Refining slot-extraction persistence across follow-up turns |
| `#489` | Open | **Unit Label Leakage** | Generic table-level unit label attached to sub-components that carry different units (residual from `#483`) | Enforcing component-level unit provenance binding |
| `#483` | Closed | **Multi-Unit Chart Mixing** | Category charts combined index points, years, and Rupiah values on a single y-axis | Separated unit-compatible series & rejected mixed-axis plotting |
| `#480` | Closed | **Number & Unit Formatting** | Inconsistent unit labels and numeric scaling in selected statistical responses | Standardized number/unit validation against source table metadata |
| `#479` | Closed | **Topic Coverage & Refusal Messaging** | Coverage gaps on standard BPS topics produced inconsistent refusal messages | Unified coverage routing and deterministic abstention templates |
| `#478` | Closed | **Follow-Up Context Loss** | Multi-turn follow-up queries lost previously established region and time-period context | Addressed via structured `chat_topic_memories` sticky region/period (`PR #385`) |
| `#477` | Closed | **Unnecessary Period Clarification** | Asking for December hotel occupancy triggered clarification prompts for January–August | Fixed temporal slot parsing to honor explicit single-month targets |
| Corpus `v2` | Ratified | **Upstream Source OCR Risk** | Pages 1–44 audit of a 442-page directory PDF showed poor OCR parity | Permanently excluded from live archive without silent backfill (`100 → 99` PDFs) |

## Pre-Release Verification Gate Example (`PR #385`, Dec 2026)

Before marking multi-topic conversation memory live on `ringkasdata.com`:
1. Database backup verified (`pg_dump` snapshot taken prior to migration).
2. Schema migration verified at head (`0015_chat_topic_memory`).
3. Container health check: `5/5` services healthy.
4. Automated smoke suite (`smoke.py`): **`9/9 PASS`**.
5. Golden statistical query monitor (`golden_queries_monitor.py`): **`11/11 PASS`**.
