# Changelog

All notable changes to this skill will be documented here. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] — 2026-04-24

### Added

- Initial public release.
- `system-learn` skill: generates a 9-file interview-grade learning package on any technical topic, structured as overview → prerequisites → fundamentals → internals → practical issues → code examples → 10 interview questions → pitfalls → extended topics.
- **Two core principles** baked in throughout: Pareto (vital 20% gets 80% of the space; explicit Pareto map confirmed with the user before any file is written) and Feynman (teach from first principles, build up to definitions, anticipate confusion).
- **3-agent default workflow**: Lead dispatches Producer A (First-Principles Teacher — 00, 01, 02, 06, 07) and Producer B (Real-World Implementer — 03, 04, 05, 08) in parallel, then a QC agent verifies Pareto-map propagation, exactly-10 interview questions, code-language correctness, and internals depth — see `references/orchestration.md`.
- **Domain-agnostic.** Works for any technical topic — software, hardware, systems, ML, infra, security, networking, databases, distributed systems, language design, kernel/driver internals, agentic systems, DSA, system design, GPU/NPU programming, compilers, OS internals, crypto.
- **Code-language rubric.** Choose by topic class: systems / OS / kernel / drivers / DSA / compilers → C/C++; GPU / NPU → CUDA C++; ML / agentic / RAG / MCP → Python; web → TypeScript/JavaScript; etc. The snippet teaches the topic in the language the topic actually lives in.
- **Internals depth bar** calibrated by `references/depth-examples.md` with five worked shallow-vs-deep examples spanning systems (ring buffer in a GPU driver), protocols (MCP), databases (PostgreSQL B+ tree), networking (Linux TCP CUBIC + BBR), and security (TLS 1.3 handshake). Demonstrates the depth bar generalizes across domains.
- **Two mock-interview variants:**
  - **Interactive** (default) — live one-question-at-a-time session with grading and follow-ups, then a summary scorecard.
  - **Non-interactive Q&A append** — writes 6 questions with strong-answer sketches to `qa.md`, append-only across rounds, for asynchronous self-study. See `references/qa-template.md`.
- **Math-rendering rules** for cross-renderer compatibility (when packages contain equations — common in CS topics) — see `references/math-rendering.md`.
- Example package checked into `examples/`.
