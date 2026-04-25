# File Templates — content spec for each of the 9 output files

This reference tells you **what to put in each file** and **how deep to go**. Read it before generating a package.

Every file targets a mid-level-to-senior **practitioner in the topic's domain** (mid-level SWE for software topics; equivalent role — control engineer, RF engineer, applied mathematician, etc. — for non-software domains). **When the topic produces code**, the language follows the topic-class rubric in SKILL.md (C/C++ for systems, Python for ML/agentic, etc.). **When the topic doesn't produce canonical code**, see the per-file notes below for the equivalent artifact.

---

## 00-overview.md

**Purpose**: Index + elevator pitch + **Pareto map**. The first file the user opens.

**Sections**:
1. **What is this?** — one paragraph defining the topic clearly, including any common synonyms and what it is *not*.
2. **Why it matters / where it's used** — 3–5 concrete systems that use it (name real systems, e.g. *"Linux's `kfifo`", "AMD's amdgpu ring buffer", "PostgreSQL's WAL"*).
3. **Interview relevance** — what roles and what depth of question typically come up (e.g. *"common in systems, driver, and infra interviews; expect both implementation from scratch and 'how does X handle concurrency' questions"*).
4. **The Pareto map — what to prioritize** — REQUIRED section. Tells the reader what's vital, supporting, niche, and deprecated. Format:

   > **Vital (study cold)** — the 20% that comes up constantly:
   > - Subtopic A — why it matters
   > - Subtopic B — why it matters
   > - Subtopic C — why it matters
   >
   > **Important (know when to use)** — comes up in specific contexts: ...
   >
   > **Niche / advanced** — worth knowing it exists: ...
   >
   > **Deprecated / avoid** — flagged so the reader skips outdated material: ...

   This section is the single most valuable part of the overview. A reader with 30 minutes should read this and know exactly where to spend those 30 minutes.
5. **How this package is organized** — one-line summary of each of the 8 other files.
6. **Suggested reading order** — for a time-pressed reader: *"If you have 30 min, read 00 → 02 → 07. If you have 2 hours, read all."*

Length: 1–2 pages. The Pareto map may push it past 1 page; don't skimp.

---

## 01-prerequisites.md

**Purpose**: What the reader must already know. Calibrate the rest of the package against this baseline.

**Sections**:
1. **Assumed knowledge** — bulleted list. Be specific: not *"C++"* but *"C++ move semantics, `std::atomic`, memory_order enum values"*; not *"Python"* but *"Python asyncio, contextvars, the `__aenter__/__aexit__` protocol"*.
2. **Brush-up refreshers** — for prereqs that are easy to forget, give a 2–4 sentence refresher. E.g. for a ring buffer: a 4-sentence refresher on memory ordering (relaxed/acquire/release/seq_cst).
3. **If you're missing prereq X, study this first** — pointers to other topics the reader should do first if they lack background.
4. **Surprising / non-obvious prereqs** — items pulled from the concept map's "Adjacent / underlying topics" bucket that a typical learner *would not realize* they need. Call them out explicitly with one sentence on *why* they bite. Examples: for "rust async" → ownership through `Pin/Unpin`, drop semantics during `await`, cancellation safety; for "PID controller tuning" → actuator saturation behaviour, sensor noise filtering, sample-rate aliasing. These are the *"I didn't know I had to learn that"* items — the discovery payload of the package.

Length: ~1 page. Do not pad. If there are genuinely few prereqs, the file is short. Section 4 is only as long as the concept-map adjacency demands — but it must exist if the concept map listed any adjacent items.

---

## 02-fundamentals.md

**Purpose**: The "textbook" layer. Core concepts, definitions, invariants, and the mental model. Still conceptual — implementation details go in 03.

**Sections**:
1. **Core definitions and invariants** — what are the data structures / protocol states / algorithmic contracts? State invariants precisely (e.g. for a ring buffer: `head == tail` means empty; `(head + 1) % N == tail` means full OR you reserve one slot OR you track count separately — pick one and state it).
2. **Core operations** — what operations does this thing support? Big-O for each. State pre/postconditions.
3. **The key trade-offs** — every good topic has 2–4 fundamental trade-offs. Name them. (Ring buffer: fixed vs dynamic size; lock-free vs locked; SPSC vs MPMC.)
4. **A minimal worked example** — walk through one concrete operation end-to-end with state before/after. Use a diagram (ASCII is fine) if it helps.

Length: 2–4 pages.

---

## 03-internals.md — THE MOST IMPORTANT FILE

**Purpose**: How it actually works inside a real system. **This is what the skill exists for.** If this file is weak, the package is worthless.

**Sections**:
1. **The "what really happens" walkthrough** — pick one real implementation (cite by name: *"amdgpu driver in Mesa", "Linux kernel `kfifo`", "the MCP Python SDK", "PostgreSQL `nbtree.c`", "the Linux TCP stack in `net/ipv4/tcp_*.c`"*). Walk through how it handles the core operation. Name actual struct fields, function names, and file paths where relevant.
2. **Key data structures and their layout** — actual field names and types. Why each field exists.
3. **The hardware / OS / runtime / network boundary** — where the abstraction meets reality. What crosses a privilege boundary, a memory domain, a network hop?
4. **Concurrency / synchronization / state model** — actual protocol. Atomics with which memory ordering? Locks with what granularity? Wait-free? MMIO writes with what fencing? State-machine transitions?
5. **Performance-critical details** — cache line layout, false sharing mitigations, branch prediction, prefetching, NUMA awareness, batching — whatever's relevant.

Length: 4–8 pages. This file should be the longest.

**Red flag check before finishing**: If a staff engineer (or domain-expert practitioner) who works on this system would read it and say *"yeah, that's basically how it works"* — good. If they'd say *"this is a decent intro"* — go deeper.

**For topics without source code** (mathematical theory, hardware design, RF, control systems, semiconductor process, biochemistry, etc.) substitute the equivalent: real equations and their derivations, real datasheets and schematics with named ICs and part numbers, real measurement procedures or laboratory protocols, real specifications. The depth bar is identical — name *specifics* (the actual equation with constants, the actual IC and pin, the actual protocol field, the actual reagent and concentration), not generalities. See `depth-examples.md` Example 6 (PID tuning) for a worked non-CS example.

See `depth-examples.md` for shallow-vs-deep examples across systems, networking, security, and a non-CS control-engineering example.

---

## 04-practical-issues.md

**Purpose**: The problems that show up in real deployments and how implementations actually solve them.

**Sections**:
1. **The failure modes** — 4–8 concrete things that go wrong. Each gets: symptom, root cause, real-world example (CVE, bug report, engineering blog post).
2. **How real implementations fix each one** — the mitigation that the canonical implementation uses, and why.
3. **The trade-offs of the fixes** — no fix is free. What does it cost (perf, complexity, memory, latency)?

Format: one subsection per issue.

**Example entry** (ring buffer):

> ### False sharing between producer and consumer
> **Symptom**: Throughput collapses on multi-core CPUs; perf counters show high cache-coherence traffic.
> **Root cause**: Producer's `head` and consumer's `tail` land in the same 64-byte cache line; every write causes MESI invalidation on the other core.
> **Real fix**: Pad `head` and `tail` to separate cache lines. See `alignas(64)` + padding in Folly's `ProducerConsumerQueue` or Boost.Lockfree's `spsc_queue`.
> **Trade-off**: Wastes ~120 bytes; irrelevant for real systems, matters for embedded.

Length: 2–4 pages.

---

## 05-code-examples.md (or 05-worked-examples.md, for non-code topics)

**Purpose**: Working code the reader can compile and study. Not pseudo-code.

**Sections**:
1. **Minimal correct implementation** — the "interview whiteboard" version. Short, complete, compiles in your head.
2. **Production-grade implementation** — one level up. Adds the concurrency, the padding, the edge cases. Still short — aim for ~100 lines, not 500.
3. **A tricky variant** — one variant an interviewer loves to ask about (e.g. *"make the SPSC ring buffer MPMC", "add async cancellation", "make it lock-free without CAS"*).
4. **Annotated walkthrough** — for each block, comment the non-obvious lines. Why `memory_order_acquire` not `seq_cst`? Why `__builtin_expect`? Why `alignas(64)`?

**For topics without code** (mathematical theory, hardware schematics, control systems, instrumentation, lab protocols, etc.), this file becomes "Worked examples": a complete worked derivation (math), a complete reference circuit with part numbers (hardware), a complete tuning procedure with named method and numbers (control), a complete measurement procedure with instruments and settings (instrumentation), a complete protocol exchange (networking). Same minimum-that-shows-the-mechanism principle, same <60-second review bar, same "tricky variant interviewers probe on" requirement. Name the file `05-worked-examples.md` if it would be misleading to call non-code content "code".

**Code style** (language follows SKILL.md rubric):
- Complete, compilable snippets (at least in isolation — includes, namespaces, no `// ...` ellipses in critical logic).
- Prefer standard library idioms over hand-rolled.
- Comment the *why*, not the *what*. `# increment head` is noise; `# release so consumer sees the payload write` is signal.

**Code quality bar** — every snippet must:
- **Show the core mechanism**, not peripheral scaffolding. If the topic is "ring buffer", the snippet is the ring buffer — not 80 lines of test harness with 10 lines of ring buffer.
- **Be the minimum that demonstrates the idea correctly**. Cut ceremony.
- **Handle the tricky bit interviewers probe on**. For a thread-safe queue: the predicate, the unlock-before-notify, the shutdown path. For an SPSC ring: cache-line alignment, cached indices, acquire/release pairing. Miss the tricky bit and the snippet is worthless.
- **Be reviewable in under 60 seconds**.

Length: 3–5 pages including code + annotations.

---

## 06-interview-questions.md

**Purpose**: The questions a real interviewer asks. Each has a hint, a strong-answer sketch, and expected follow-ups.

**Format**: **exactly 10 questions** organized by difficulty. Not 8, not 15 — 10.

```
### Q1 (warm-up): <question>

**What the interviewer is looking for**: <one sentence>

**Strong answer sketch**:
- <bullet 1>
- <bullet 2>
- ...

**Likely follow-ups**:
- "<follow-up question>" — <what a good answer looks like>
- "<follow-up question>" — <what a good answer looks like>

**Red flags**: <what a weak candidate says here>
```

**Mix of question types** (include at least one of each):
- **Implement**: "Write a thread-safe ring buffer."
- **Explain internals**: "How does the GPU know new commands are in the ring?"
- **Debug / diagnose**: "This ring buffer slows to a crawl under load. What do you check first?"
- **Design trade-off**: "Ring buffer or linked list of batches for a logging system? Why?"
- **Edge case / gotcha**: "What happens if the producer is preempted mid-enqueue?"

Length: 3–5 pages total. Each question gets ~1/3 to 1/2 page.

---

## 07-pitfalls-and-red-flags.md

**Purpose**: What weak candidates say, and what the interviewer silently notes.

**Sections**:
1. **Common misconceptions** — things people get wrong. State the misconception, then the correction.
2. **Interviewer red flags** — phrases / approaches signaling *"this person has read about it but hasn't done it"*. Include the phrase and what's actually wrong with it.
3. **Green flags** — phrases / approaches signaling depth. The user can practice these.

**Example entry** (red flag):

> **Red flag**: *"I'd just wrap it in a mutex."*
> **Why it's a red flag for mid-to-senior roles**: Ring buffers are specifically chosen when you want to *avoid* general-purpose locking. Saying "just use a mutex" for a topic whose point is lock-freedom signals the candidate doesn't know why this data structure exists.
> **Better**: *"For SPSC, atomic head/tail with acquire/release. For MPMC, a bounded lock-free queue, or admit a lock is fine if throughput isn't the constraint."*

Length: 2–3 pages.

---

## 08-extended-topics.md

**Purpose**: What to study next. Helps the user decide where to go deeper.

**Sections**:
1. **Closely related topics** — 4–8 topics that share concepts. For each: one-sentence "why it's related".
2. **One level deeper on this topic** — papers, source trees, books, engineering blog posts. Specific (file names, chapter numbers).
3. **Adjacent interview topics that often pair with this one** — interviewers love combination questions.
4. **From the concept map: what you'd be missing if you only studied the named topic** — items pulled from the concept map's "Adjacent / underlying" bucket that didn't make the vital 20% but are essential context for true fluency. One-sentence "why it would bite you if you skipped it." This is the second half of the discovery payload (paired with 01-prerequisites.md section 4): together they tell the reader *what they didn't know they needed to learn*.

Length: 1–2 pages. Short file. Section 4 is required if the concept map listed any adjacent items — it's how the package fulfils its discovery promise.

---

## General quality bar across all files

**Writing style — Feynman applies throughout**:

- **Build up to definitions**, don't lead with them. Start with the problem or an analogy.
- **Every non-trivial concept gets a "why it exists" sentence.** What did people do before? What was broken?
- **Use concrete analogies for abstract concepts** — especially memory models, consensus, cache coherence, scheduling, congestion control. A worked analogy beats three paragraphs of formalism.
- **Anticipate confusion.** *"The thing people get wrong here is …"* / *"Don't confuse this with …"*
- **Check for understanding.** End major sections with a test — a question the reader should now be able to answer.
- **If a paragraph is a list of facts with no narrative, rewrite it.**

**Content weighting — Pareto applies throughout**:

- **Spend content proportional to importance.** The vital 20% gets deep treatment.
- **Label importance inline where it matters.** *"Rarely used in practice — mentioned so you recognize it, not something to master."*
- **Call out deprecated practices explicitly.** Don't just avoid them — name them and tell the reader *why* they're outdated.

**Other rules**:

- **No AI-slop phrases**: no *"in today's fast-paced world"*, no *"it's important to note that"*, no *"in summary, we can see that"*. Just write directly.
- **No filler**: if a section would be three obvious sentences, make it one.
- **Prefer concrete over abstract**: *"amdgpu uses a 64KB ring by default"* beats *"ring sizes are implementation-specific"*.
- **Cite sources inline** when a claim is non-obvious. Source-tree citations are best (`drivers/gpu/drm/amd/amdgpu/amdgpu_ring.c:amdgpu_ring_alloc`). Blog/doc URLs are OK when source isn't accessible.
- **Equations** (when relevant) follow the rules in `math-rendering.md` — inline `$...$`, multi-line `$$`, `\lt`/`\gt` not `<`/`>`.
