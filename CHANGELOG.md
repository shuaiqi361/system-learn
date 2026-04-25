# Changelog

All notable changes to this skill will be documented here. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] — 2026-04-25

### Added

- **Concept Map step** in Mode 1 — before deriving the Pareto map, the lead now expands the user's prompt into a richer concept map (10–25 keywords, sub-concepts, named techniques, adjacent topics) and confirms it with the user. Adjacent topics are pulled from areas the user *didn't name but probably needs*. The confirmed map travels to the producers and drives the new "discovery payload" sections of the package. This is now the highest-leverage step in the skill.
- **Discovery sections in two of the 9 files**:
  - `01-prerequisites.md` gains a section 4: *"Surprising / non-obvious prereqs"* — items from the concept map's adjacent bucket the user wouldn't realize they need, with one-sentence "why it bites".
  - `08-extended-topics.md` gains a section 4: *"From the concept map: what you'd be missing if you only studied the named topic"* — the second half of the discovery payload.
- **Mode 2 mock interview now probes adjacency.** Question assembly changes from "2 anchor + 4 fresh-harder" to **"2 anchor + 3 fresh-harder + 1 adjacency probe"** — the adjacency question tests whether the user knows a concept-map adjacent topic they may not have studied. Both interactive and Q&A-append variants get this split.
- **Sixth depth example: PID controller tuning** (control engineering — non-software topic). Demonstrates that the depth bar — named formula (Ziegler-Nichols closed-loop), named industrial controller (Rockwell `PIDE` block) with named tunable parameters, named reference (Åström & Hägglund), named failure mode (cascade windup with `WindupHIn` mitigation) — generalizes cleanly from CS to non-software domains.
- **Per-file guidance for non-code topics** in `references/file-templates.md`:
  - `03-internals.md`: substitute equations / datasheets / lab procedures / specs for struct fields and file paths. Same depth bar.
  - `05-code-examples.md` may become `05-worked-examples.md`: derivation, schematic, tuning procedure, or protocol exchange in place of code. Same minimum-that-shows-the-mechanism principle.

### Changed

- **Code-language rubric is now explicitly illustrative**, not exhaustive. Added a leading note that for topics outside the table (math, RF, control, hardware, biochemistry) the "code" slot becomes the canonical artifact a practitioner uses. Added a catch-all row.
- **Audience phrasing generalized** from "mid-level SWE" to **"mid-level practitioner in the topic's domain"** (mid-level SWE for software topics, equivalent role for non-software domains). Applied in `SKILL.md` and `references/file-templates.md`.
- **SKILL.md description and README** broadened to explicitly call out non-software domains (control theory, RF, semiconductor design) as supported.
- **Producer A and Producer B prompts** now receive the confirmed concept map as a separate field; both have lane notes clarifying which file owns the discovery payload (Producer A → `01` section 4; Producer B → `08` section 4).
- **QC checklist** gains a new check: **"Concept-map propagation (discovery payload)"** — verifies adjacent topics from the concept map actually appear in `01` section 4 and `08` section 4. If the concept map listed (e.g.) Pin/Unpin as adjacent and neither file mentions it, that's a CRITICAL flag. Subsequent QC items are renumbered.

### Fixed

- **`.gitignore`** now excludes `memory-bank/` (was previously only excluding `CLAUDE.md`). `memory-bank/` is local runtime state and must never be committed.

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
