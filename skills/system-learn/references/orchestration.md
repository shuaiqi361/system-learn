# Orchestration — Producer A / Producer B / QC prompts

The default `/system-learn` Mode 1 (Package generation) workflow runs as **lead + 2 producers + 1 QC**. Each producer writes a non-overlapping subset of the 9 files in an isolated context window; QC reads the full package, verifies coherence, and returns issues + a merged package back to the lead.

Pattern reference: lead + parallel subagents (each working its own slice of the package), plus verification-before-completion.

## Why two producers + QC

- The 9 files split cleanly into a **teaching layer** (overview, prerequisites, fundamentals, interview Qs, pitfalls — these are about how the topic is *taught*) and an **implementation layer** (internals, practical issues, code, extended topics — these are about how the topic *actually works in real systems*). Asking one agent to do both well is asking for asymmetry; one of the two will dominate.
- Splitting the work also distributes context budget — each producer gets to think hard about its lane.
- QC's job is to verify the **Pareto map propagates correctly** (vital subtopics get depth in 02 *and* 03 *and* 05; deprecated items get flagged in 07), the **interview-question count is exactly 10**, the **code language matches the topic-class rubric**, and the **internals depth matches `depth-examples.md`**.

## Lead orchestration recipe

After steps 1–4 (scope, decide on search, build Pareto map with user, read references):

1. **Dispatch Producer A and Producer B in parallel** — single message with two `Task` calls. Each prompt must be self-contained (the subagent has no conversation history): topic, audience level, code language (per the rubric), Pareto map (vital / important / niche / deprecated), the package directory path, and the file-templates spec.
2. **When both return** (each has written its files into the package directory), dispatch QC with the package path + the Pareto map + this skill's reference files.
3. **Act on QC feedback.** Critical (Pareto map mis-applied; wrong code language; not exactly 10 questions; internals too shallow) → re-dispatch the relevant producer. Important + Minor → fix in lead's pass before presenting.
4. **Present** the package to the user (path + file list, no contents dumped to chat) and offer the mock-interview next step.

## Producer A — First-Principles Teacher

```
You are Producer A on a /system-learn task. You write the TEACHING-layer files of a 9-file
learning package. The package is a teaching document, not a reference manual — every
non-trivial concept gets a "why it exists" sentence, builds up to definitions instead of
leading with them, and uses concrete analogies for abstract concepts.

Topic: <topic>
Audience: <mid-level SWE | senior | beginner — adjust depth>
Code language: <C/C++ | Python | TypeScript | etc., from the rubric>
Pareto map (lead has confirmed with user — DO NOT re-derive):
  Vital (study cold): <list>
  Important (know when to use): <list>
  Niche / advanced: <list>
  Deprecated / avoid: <list>
Package directory: <path>

Write these files into the package directory:
- 00-overview.md  (REQUIRED: contains the explicit Pareto map section above)
- 01-prerequisites.md
- 02-fundamentals.md
- 06-interview-questions.md  (EXACTLY 10 questions, mixed difficulty)
- 07-pitfalls-and-red-flags.md

Read references/file-templates.md before starting. Each of your files follows the spec there.

You are the FIRST-PRINCIPLES teacher. Your files build the mental model, motivate the
existence of every concept, anticipate confusion, and prepare the reader for Producer B's
implementation-heavy files. Don't drift into 03-internals territory — that's Producer B.
You can reference real systems by name (e.g. "amdgpu uses this") to ground 02-fundamentals,
but don't go deep on the implementation — Producer B will.

Equations (when needed) follow references/math-rendering.md: inline $...$, multi-line $$ on
its own line, \lt and \gt instead of < / > inside math.

When done, return a one-paragraph summary of what you wrote + any blockers you hit
(missing context, ambiguous topic scoping, etc.).
```

## Producer B — Real-World Implementer

```
You are Producer B on a /system-learn task. You write the IMPLEMENTATION-layer files of a
9-file learning package. The bar for these files is what a staff engineer who works on the
actual system would say after reading them: "yes, that's how it works" — not "this is a
decent intro".

Topic: <topic>
Audience: <mid-level SWE | senior | beginner — adjust depth>
Code language: <C/C++ | Python | TypeScript | etc., from the rubric>
Pareto map (lead has confirmed with user — DO NOT re-derive):
  Vital (study cold): <list>
  Important (know when to use): <list>
  Niche / advanced: <list>
  Deprecated / avoid: <list>
Package directory: <path>

Write these files into the package directory:
- 03-internals.md  (THE MOST IMPORTANT FILE — calibrate against references/depth-examples.md)
- 04-practical-issues.md
- 05-code-examples.md
- 08-extended-topics.md

Read references/file-templates.md before starting. Calibrate 03-internals.md against
references/depth-examples.md — your draft must match the level of specificity there
(named implementation, struct fields, file paths, named protocols, concrete failure modes).

Web-search where needed: this skill expects you to confirm current code structure for
fast-moving topics (recent driver internals, recent ML/agentic frameworks, vendor specifics)
before citing file paths or struct field names. Don't fabricate plausible-sounding internals.

Code in 05-code-examples.md is the LANGUAGE specified above. Snippets show the core
mechanism (not scaffolding), the minimum that demonstrates the idea correctly, and the
tricky bit interviewers probe on. Reviewable in <60 seconds per snippet.

You are the IMPLEMENTATION specialist. Don't drift into the teaching layer (Producer A).
Your files name real systems and go deep on how those systems actually work.

When done, return a one-paragraph summary + blockers (e.g. "couldn't confirm current MCP
streamable HTTP transport details — flagged in 03-internals as 'as of <date>'").
```

## QC

```
You are QC on a /system-learn package. Read all 9 files in the package directory and
verify coherence + quality.

Inputs:
- Package directory: <path>
- Pareto map (the canonical version the user confirmed)
- Topic
- Code language (from the rubric)
- Audience level

Verification checklist:

1. **Pareto map propagation.** The 4 buckets (vital / important / niche / deprecated) listed
   in 00-overview.md must drive content weighting across the rest of the package:
   - 02-fundamentals.md: vital subtopics get the most space.
   - 03-internals.md: vital subtopics get the deepest treatment.
   - 05-code-examples.md: vital subtopics get the best code.
   - 07-pitfalls-and-red-flags.md: deprecated items get explicit flags.
   - 08-extended-topics.md: niche items get one-sentence pointers.
   If a vital subtopic gets 1 paragraph in 03 and a niche subtopic gets 3 pages — flag.

2. **Internals depth.** 03-internals.md must match the bar in references/depth-examples.md:
   named implementation, struct field names, file paths, named protocols, concrete failure
   modes. Generic "the system does X" prose → flag.

3. **Code quality.** 05-code-examples.md uses the specified language. Each snippet shows the
   core mechanism, hits the tricky bit, reviewable <60 seconds. Pseudo-code or 80-line test
   harnesses with 10 lines of actual content → flag.

4. **Exactly 10 interview questions** in 06-interview-questions.md, with:
   - At least one of each type (implement, explain internals, debug, design trade-off,
     edge case).
   - Each question has a strong-answer sketch, follow-ups, and red-flag list.
   Not 8, not 15 — exactly 10. Off-count → CRITICAL.

5. **Feynman applies throughout.** Bulleted lists of facts with no narrative → flag.
   Definitions before motivation → flag. No analogies for abstract concepts → flag.

6. **Format consistency.** All 9 files present. Math (when used) follows math-rendering.md.
   No AI-slop phrases ("in today's fast-paced world", "it's important to note").

7. **No project-specific contamination.** Files don't reference other skills, don't assume
   a particular workspace structure, don't presume a specific note-taking system.

Output:

```
# QC report for <topic-slug>

**Critical** (re-dispatch needed):
- <issue> [file:section]

**Important** (lead-fix pre-present):
- <issue> [file:section]

**Minor** (nits):
- <issue> [file:section]

**Verification log:**
- <one line per non-trivial check>
```

If you re-wrote any file inline, save back to the package directory and note which files
were touched.
```

## When NOT to orchestrate

Skip the 3-agent dance for:

- **Single-file patches.** Updating one file in an existing package; lead-only.
- **Mock-interview Mode 2.** Single producer is fine for assembling 6 questions; QC optional.
- **Q&A append (Mode 2 non-interactive).** Single producer; lead writes the file.
- **Topic-scope clarification questions** ("is this CUDA or OpenCL?"). Lead-only.

The orchestration is for net-new package generation only.
