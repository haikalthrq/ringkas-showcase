# Architecture & Reliability Boundaries

This document summarizes the high-level engineering architecture of **RINGKAS** without exposing proprietary implementation code, internal prompts, or deployment secrets.

## 1. Core Stack & Responsibilities

| Layer | Technology | Responsibility |
| :--- | :--- | :--- |
| **Frontend** | React, TypeScript, Vite | Bilingual UI (ID/EN), verified public example viewer, catalog browser, citation inspection |
| **API & Orchestration** | FastAPI, Haystack | Query routing, clarification gates, grounding checks, citation serialization, owner-scoped auth |
| **Document Parsing** | Docling (`TableFormer ACCURATE`) | Offline PDF layout and hierarchical statistical table extraction |
| **Vector Retrieval** | Qdrant | Semantic retrieval over chunked narrative and structured table evidence |
| **System of Record** | PostgreSQL | Immutable corpus release manifests, verified provenance metadata, chats, turns, and multi-topic memory |
| **Object Storage** | Garage | Immutable storage of original BPS PDF sources and parsed artifacts |
| **Deployment & Ingress** | Docker Compose, Caddy | Isolated containerized services and TLS reverse proxy |

## 2. Source Immutability & Corpus Governance

- **Original sources are immutable:** SQL owns corpus release versions and verified provenance links; original historical PDFs are never silently mutated or overwritten.
- **Explicit corpus amendment (`v1 → v2`, 24 Nov 2026):** The initial frozen DKI Jakarta selection (`v1`) contained 100 publications released through 26 October 2026. After OCR parity auditing on pages 1–44 of a 442-page directory (*Direktori Perusahaan Konstruksi Provinsi DKI Jakarta 2025*) revealed unacceptable extraction risk, the publication was permanently excluded **without backfilling an older document**, establishing the ratified `v2` catalog of **99 publications** alongside live nationwide BPS Web API access.

## 3. Multi-Topic Structured Conversation Memory (`PR #385`)

Long statistical Q&A sessions often switch regions, periods, and topics (*"balik ke data kemiskinan yang tadi, kalau 2024 saja?"*). RINGKAS solves this without adding an extra vector database or extra LLM call per turn:

- **Owner-scoped PostgreSQL table (`chat_topic_memories`):** Composite foreign keys (`ON DELETE CASCADE`) isolate memory strictly per `(owner_id, chat_id, turn_id)`.
- **Zero scalar truth caching:** Memory stores only scope metadata and verified publication/citation provenance—**never** raw numerical figures treated as ground truth. Numbers are always re-grounded against verified sources.
- **Bounded eviction:** Configurable limits (`CONVERSATION_RECENT_TURNS_LIMIT=6`, `CONVERSATION_MAX_TOPICS=20`) with LRU/oldest-update eviction.
- **Bibliography / source follow-up guard:** Requests asking for the source or bibliography of a previous answer resolve strictly from verified conversation memory and **never fall back to global Qdrant search** (eliminating cross-region citation leakage). Ambiguous references trigger `SOURCE_TOPIC_AMBIGUOUS`; missing prior sources return `NO_PRIOR_SOURCE`; corpus release updates surface `SOURCE_RELEASE_CHANGED` transparently.
- **Sticky region & explicit correction:** Preserves active region/administrative level across follow-ups while honoring explicit user corrections (*"Kabupaten, bukan Kota Malang"*) and relative trend windows (`last_n_years`).

## 4. Known Operational Limitations (Transparently Documented)

- **Single-VPS backup trade-off:** Initial MVP relies on scheduled local PostgreSQL backups (`pg_dump`) rather than multi-region failover; off-VPS automated disaster recovery is tracked as a post-MVP operational milestone.
- **Corpus scope boundary:** Deep PDF table citations currently cover the verified 99-publication DKI Jakarta archive, while broader national queries rely on BPS Web API dynamic tables; queries outside both sources trigger explicit refusal rather than unverified generation.
