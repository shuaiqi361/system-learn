---
name: system-learn
description: Generate a deep, interview-grade learning package on any technical topic — and optionally run a mock interview. Triggers on "/system-learn <topic>" or phrases like "systematically learn X", "deep dive on X", "prepare for an interview on X", "study guide for X", "teach me X end-to-end". Mock-interview mode triggers on "quiz me on X", "mock interview me on X", "test me on X" — interactive live grading by default; non-interactive Q&A-append variant available. Works for any technical topic where the user wants interview-depth understanding, not a shallow overview — software, hardware, systems, ML, infra, security, networking, databases, distributed systems, language design, kernel/driver internals, agentic systems, DSA, system design, GPU/NPU programming, compilers, OS internals, crypto. Output is a 9-file learning package; choose code language by topic (systems → C/C++; ML/agentic → Python; otherwise idiomatic for the topic).
license: MIT
version: 1.0.0
allowed-tools:
  - Task
  - Read
  - Write
  - Bash
  - Glob
  - Grep
  - WebSearch
  - WebFetch
---

# system-learn

Generate a multi-file learning package that takes a technical topic from prerequisites all the way down to how it works inside real drivers / kernels / production code, with concrete code, interview-style problems, and red-flag pitfalls. Then optionally run a **mock interview session** against that package.

## Two modes

1. **Package generation** (default) — produce a 9-file Markdown learning package.
2. **Mock interview** — run a live (interactive) or non-interactive (Q&A-appended) interview session, using an existing package plus harder questions.

Pick mode from the user's phrasing. If genuinely ambiguous, ask: *"Want me to (a) generate the learning package first, or (b) jump straight into a mock interview?"*

## Two core principles — apply throughout

**Pareto Principle — 20% of the topic delivers 80% of the value.** Identify the vital 20% before writing. The package weights accordingly: most content, deepest internals, best code go to the vital 20%; the long tail gets brief mention or a pointer. **Label** what's vital, supporting, niche, and deprecated. The overview file MUST contain an explicit Pareto map — without this, the reader doesn't know where to spend effort.

**Feynman Technique — teach it, don't list it.** Explain from first principles. Use a concrete analogy or worked example before the formal definition. Anticipate confusion ("the thing that trips everyone up here is X"). Avoid jargon until you've earned it. Check for understanding at the end of each major concept. A bulleted list of facts with no narrative isn't teaching — rewrite it.

These principles aren't a separate step. The per-file spec in `references/file-templates.md` assumes both are active throughout.

## Code language selection

Choose by topic class — the package's code should match what real practitioners use:

| Topic class | Code language |
|---|---|
| Systems / OS / kernel / drivers / networking / DSA / compilers / C++ language | **C / C++** (C++17/20 idioms; C if the topic is idiomatically C — kernel code, libc) |
| GPU kernels / NPU / SIMT programming | **CUDA C++** (Triton snippets where relevant) |
| ML training / inference / RAG / agents / MCP / model internals / agentic systems | **Python** |
| Web / frontend / browser internals | **TypeScript / JavaScript** |
| Security / protocols / crypto | **C / C++** (or Rust if the canonical impl is in Rust) |
| Distributed systems / databases / storage | **C / C++ / Go / Rust** — match the canonical implementation cited in 03-internals |

If the user explicitly specifies a language, follow that. The principle: the snippet teaches the topic in the language the topic actually lives in.

## Mode 1 — Package generation

The default workflow runs as **lead + 2 producers + 1 QC**. See `references/orchestration.md` for full prompts. Lanes: Producer A is the *First-Principles Teacher* (files 00, 01, 02, 06, 07 — overview, prerequisites, fundamentals, interview questions, pitfalls). Producer B is the *Real-World Implementer* (files 03, 04, 05, 08 — internals, practical issues, code examples, extended topics). QC verifies Pareto-map alignment, exactly-10 interview questions, code-language correctness, and internals depth (calibrated against `references/depth-examples.md`).

### Steps

1. **Scope the topic** (lead, 15 sec). Ask only if genuinely ambiguous (e.g. "GPU programming" → CUDA? OpenCL? SIMT in general? NPU?). Default audience: mid-level SWE; depth target: "could the reader answer a staff-level *how does this actually work inside the driver/kernel/runtime?* question after reading this?". Adapt if the user signals different level.
2. **Decide on web search** (lead). Search when the topic is fast-moving (recent LLM internals, agentic frameworks, MCP, recent driver internals, vendor specifics) or when citing real open-source implementation requires confirming current code structure. Skip for classic CS / language features / fundamentals — training knowledge is enough.
3. **Build the Pareto map** (lead, before any file writing). Identify the vital 20% as four buckets — vital / important / niche / deprecated. Tell the user the map briefly:
   > *"Before I write the package — here's what I think is the vital 20% for [topic]: [3 bullets]. I'll weight the package toward these and briefly cover [supporting items]. I'll flag [deprecated item] as outdated. Sound right, or want to reshape priorities?"*
   Wait one turn for adjustment, then proceed. **This is the highest-leverage step in the whole skill** — it prevents 40-page packages that cover everything equally.
4. **Read the references** before writing. `references/file-templates.md` (per-file spec) is required reading; `references/depth-examples.md` is consulted while writing `03-internals.md`; `references/math-rendering.md` is consulted whenever the package contains equations.
5. **Dispatch Producer A and Producer B in parallel** (one message, two `Task` calls). Pass the Pareto map, code language, and audience level to both. Producers write their files independently into the package directory.
6. **Dispatch QC.** QC reads all 9 files, verifies the Pareto map propagates correctly into content weighting, confirms exactly 10 interview questions in `06-interview-questions.md`, confirms code-language correctness, calibrates internals depth against `depth-examples.md`, and produces a Critical / Important / Minor issue list.
7. **Act on QC feedback** (lead). Critical → re-dispatch the relevant producer. Important + Minor → fix in lead's pass.
8. **Present.** Tell the user the package directory path and the 9 files. Do not dump file contents into chat. Offer the next step: *"When you're ready, say **'mock interview me'** and I'll quiz you using these materials plus harder questions not covered here."*

### The 9 files

```
<topic-slug>-learning-package/
├── 00-overview.md            # index + elevator pitch + Pareto map (REQUIRED)
├── 01-prerequisites.md
├── 02-fundamentals.md
├── 03-internals.md           # the most important file — depth bar
├── 04-practical-issues.md
├── 05-code-examples.md
├── 06-interview-questions.md # exactly 10 questions
├── 07-pitfalls-and-red-flags.md
└── 08-extended-topics.md
```

Use kebab-case for the slug (`ring-buffer`, `mcp-protocol`, `tcp-congestion-control`). Default output location: `./<topic-slug>-learning-package/` in the user's working directory.

### Quality bar

- **Pareto map is visible and correct** in `00-overview.md`. Content weighting follows it.
- **Files teach, not list.** A reader finishing any file should be able to *explain it to a colleague over coffee*, not just recite definitions.
- **Internals go inside the system.** Real struct names, real file paths, named protocols — see `references/depth-examples.md` for the calibration bar.
- **Practical issues are concrete.** Not "cache coherence" but "false sharing between producer/consumer cache lines on x86, mitigated by 64-byte padding".
- **Code is the minimum that shows the core mechanism.** Reviewable in <60 seconds per snippet. Cut scaffolding.
- **Exactly 10 interview questions** with strong-answer sketches, follow-ups, red flags.
- **Pitfalls identify red flags and deprecated practices.**

If any check fails, fix before presenting.

## Mode 2 — Mock interview

Two variants. Pick by user phrasing:

- **Interactive (default)** — live session: ask one question, grade, follow up. User says "quiz me", "mock interview me", "test me".
- **Non-interactive Q&A append** — write the questions and strong-answer sketches to `qa.md` (or append if it exists) without running a live session. User says "give me Q&A on X", "study cards for X", "questions and answers on X".

### Interactive variant

1. **Gather source material.** Look for an existing `<topic-slug>-learning-package/` (current conversation context first, then user's working directory). If nothing found, ask: *"I don't have a package for this topic. Generate one first, or go in cold?"*
2. **Assemble 6 questions for a focused 30–45 minute session.**
   - **2 anchor questions** from the existing package.
   - **4 fresh harder questions** not in the package (edge cases, unusual angles, combinations with adjacent topics). For fast-moving topics, web-search "[topic] senior staff interview question" to surface real recent ones.
   - At least 1 question must ask for code (sketch or write).
   - At least 1 question must probe internals.
3. **Run the session.** Ask one question at a time. Never dump a list. After each answer:
   - Grade on substance (correct?), depth (did they go to internals?), structure (clear?), red flags (would a strong candidate have said that?).
   - Specific feedback. Reference the relevant package section if applicable.
   - Follow up on shallow answers — real interviews push.
4. **Summary scorecard** after all 6: overall strengths, weaknesses, top 2–3 things to study before a real interview.

### Non-interactive Q&A append variant

Same question-assembly logic, but instead of a live session: write all 6 questions to `<topic-slug>-learning-package/qa.md` (creating or appending), each with a complete strong-answer sketch + follow-ups + red flags + green-flag phrasing. The user reads it as study material. See `references/qa-template.md` for the exact format.

### Quality bar for interview feedback

- **Specific.** "Good answer" is useless. "You correctly identified the memory ordering issue but missed that x86 is TSO, so the `memory_order_release` on the producer is redundant — a staff-level interviewer would press on that" is the bar.
- **Honest.** Weak answer → say so, constructively. Goal is passing the real interview, not feeling good in the mock.
- **Anchored in internals.** If the package covered it, point to the section. If not, explain the internal the candidate should have mentioned.

## Depth discipline — the one thing that matters most

What separates this skill from a generic "explain X" is **how deep `03-internals.md` goes**. Output that reads like a Wikipedia article is wrong. The bar: a staff engineer reading `03-internals.md` says *"yes, they actually understand how this works"* — not *"this is a decent intro"*.

Calibrate against `references/depth-examples.md` (worked shallow-vs-deep examples for ring buffer, MCP, B+ tree, TCP congestion control, TLS handshake). If your draft doesn't match the level — named implementations, real struct fields, real file paths, named protocols, concrete failure modes — rewrite it.

## References

- `references/file-templates.md` — per-file content spec. **Read in full at the start of Mode 1.**
- `references/depth-examples.md` — shallow-vs-deep examples across systems and networking. **Consult while writing `03-internals.md`.**
- `references/orchestration.md` — Producer A / Producer B / QC prompt templates.
- `references/math-rendering.md` — math delimiter rules for cross-renderer compatibility (when packages contain equations).
- `references/qa-template.md` — format for Mode 2's non-interactive Q&A-append variant.
