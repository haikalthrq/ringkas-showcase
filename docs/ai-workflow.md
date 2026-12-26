# AI-Assisted Engineering & Human Ownership Disclosure

RINGKAS is built using a **specification-driven agentic engineering workflow**—coding agents help draft implementation code and refactors, while the human owner retains strict control over specifications, data governance, verification, and release gates.

## Ownership Split

| Activity | Owner | How It Is Enforced |
| :--- | :--- | :--- |
| **Product scope, corpus selection & exclusion policy** | Human | Written contracts (`CORPUS-SCOPE.md`, `MVP-SCOPE.md`) and explicit ratification (`v1 → v2` 99-PDF freeze) |
| **Acceptance criteria & edge-case specs** | Human | Issue specs define exact refusal cases, primary BPS source checks, and regression expectations before coding |
| **Implementation drafting & refactors** | Coding agents + Human review | Scoped PRs with diff review against architectural invariants (`verify_architecture.py`) |
| **Benchmark protocol & failure preservation** | Human + scripted pipelines | Frozen manifests, `SHA256SUMS`, zero silent deletion of ambiguous/confounded runs |
| **Live black-box QA & release decisions** | Human | Double-reproduction against official BPS PDFs/APIs, smoke tests, and golden-query checks prior to deploy |
