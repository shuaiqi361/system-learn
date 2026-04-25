# Q&A append template — Mode 2 non-interactive variant

When the user asks for "Q&A on X", "study cards for X", "questions and answers on X" instead of a live mock interview, write the questions to `<topic-slug>-learning-package/qa.md` (creating or appending) using this format.

The file is **append-only**: subsequent runs add new dated sections at the top. The user reads `qa.md` as study material — it's not a transcript of a live session, it's a curated set of questions with strong-answer sketches the reader can quiz themselves with.

## File schema

```markdown
# Q&A — <topic title>

Maintained by /system-learn (mock-interview Q&A append mode). Newest entries at the top.

---

## <today's date> — round N

<6 questions, see per-question format below>

---

## <previous date> — round N-1

<previous Q&A>

---
```

## Per-question format

Use this exact structure for each question:

```markdown
### Q<n>: <question>

**Difficulty**: <warm-up | medium | hard | staff-level>
**Type**: <implement | explain internals | debug | design trade-off | edge case>
**Source**: <package | new>

**What the interviewer is looking for**:
<1–2 sentences on the signal a strong answer carries.>

**Strong answer sketch**:
<3–6 bullets capturing the answer at a level a senior engineer would give. Concrete, with
named primitives / structs / file paths / equations where relevant. Bullets ≠ list-of-facts —
each bullet should be enough scaffolding for the reader to expand into a real explanation.>

**Likely follow-ups**:
- *"<follow-up question>"* — <one-line on what a good answer looks like>
- *"<follow-up question>"* — <one-line on what a good answer looks like>

**Red flags** (what a weak candidate says):
<1–3 bullets, each with the phrasing AND why it's a red flag.>

**Green flags** (what a strong candidate says):
<1–3 bullets, each with the phrasing AND why it signals depth.>
```

## Question selection

Same logic as the interactive variant:

- **2 anchor questions** drawn from the existing `06-interview-questions.md` (if a package exists). Cite as `Source: package`.
- **4 fresh harder questions** not in the package — edge cases, unusual angles, combinations with adjacent topics. Cite as `Source: new`.
- **At least 1 question must ask for code** (sketch or write).
- **At least 1 question must probe internals** (how does this actually work).

For fast-moving topics (recent agentic frameworks, recent driver internals), web-search "[topic] senior staff interview question" and similar to surface real recent ones.

## Quality bar

Same standards as the package's `06-interview-questions.md`:

- Strong-answer sketches use **named primitives** — real struct fields, real file paths, real algorithm names. Generic answers without specifics → rewrite.
- Red flags include **the actual phrasing** the weak candidate would use, not a paraphrase. Reader can recognize the trap.
- Green flags are **practiceable** — phrasings the user can rehearse.

## Why append-only

The user iterates: round 1 today, round 2 next week, round 3 the week after. Each round adds harder questions or different angles. Trampling the prior rounds destroys exactly the longitudinal record that makes `qa.md` valuable as study material.

Pruning is the user's call, not the skill's. If `qa.md` grows large, the user can hand-edit (move older rounds to an archive section, drop superseded questions, etc.). The skill never overwrites prior rounds.
