# system-learn

A Claude Code skill that turns a technical topic into a 9-file interview-grade learning package: overview → prerequisites → fundamentals → **internals** → practical issues → code examples → 10 interview questions → pitfalls → extended topics. Then optionally runs a mock interview session against that package.

Works for any technical topic where you want interview-depth understanding rather than a shallow overview — software, hardware, systems, ML, infra, security, networking, databases, distributed systems, GPU programming, compilers, OS internals, crypto, agentic systems, DSA — and non-software technical domains like control theory, RF, or semiconductor design (the depth bar generalizes from "named struct fields" to "named industrial controllers and equation terms"; see the worked PID-tuning depth example).

## What you get

Hand the skill a topic (`/system-learn <topic>`) and you get back a directory like:

```
ring-buffer-learning-package/
├── 00-overview.md            # elevator pitch + the Pareto map (vital / important / niche / deprecated)
├── 01-prerequisites.md       # what you must already know
├── 02-fundamentals.md        # the textbook layer — concepts, invariants, trade-offs
├── 03-internals.md           # the most important file — how it actually works inside real systems
├── 04-practical-issues.md    # the failure modes that show up in deployment + how implementations fix them
├── 05-code-examples.md       # working code (language picked by topic class), reviewable in <60 seconds
├── 06-interview-questions.md # exactly 10 questions, with strong-answer sketches + follow-ups + red flags
├── 07-pitfalls-and-red-flags.md  # what weak candidates say + what strong candidates say
└── 08-extended-topics.md     # what to study next
```

The output reads like a tutorial, not a reference manual. Two principles drive it:

1. **Pareto** — 20% of the topic delivers 80% of the value. The package weights accordingly: vital subtopics get the deepest treatment in 02, 03, and 05. The skill confirms its Pareto map with you before writing anything, so you can reshape priorities to your interview target.
2. **Feynman** — teach from first principles. Build up to definitions instead of leading with them; use concrete analogies for abstract concepts; anticipate confusion. A reader finishing any file should be able to *explain it to a colleague over coffee*, not just recite definitions.

## Why it's different

- **Discovers what you don't know you need.** Before writing, the skill expands your topic into a **concept map** — including adjacent and foundational topics you didn't name. You confirm or reshape it, and the package surfaces those *"I didn't know I had to learn that"* items in `01-prerequisites.md` (a "surprising / non-obvious prereqs" section) and `08-extended-topics.md` (a "what you'd be missing if you only studied the named topic" section). The major value isn't just depth on what you asked for — it's *pointing at the surrounding knowledge you need to actually understand it*.
- **Internals are the point.** Most "explain this topic" output reads like a Wikipedia article. This skill aims for *"a staff engineer (or domain-expert practitioner) who works on this system would say yes, that's how it works"*. Calibrated against six worked depth examples covering systems, protocols, databases, networking, security — and one non-software example (PID controller tuning) that shows the depth bar generalizing.
- **9 files, not one wall of text.** You can study a section, use the package as reference during interview prep, return to specific files later. The structure is the same across topics so you build muscle memory.
- **Code in the topic's actual language — or the canonical artifact when the topic isn't code.** C/C++ for systems, Python for ML/agentic, Rust for crypto when canonical, TypeScript for web — and for non-software topics (control theory, RF, math), the artifact becomes a derivation, schematic, or tuning procedure. The principle: show the topic in the form the topic actually lives in.
- **Two producers + QC.** Producer A is the *first-principles teacher* (overview, prerequisites, fundamentals, interview questions, pitfalls). Producer B is the *real-world implementer* (internals, practical issues, code, extended topics). QC verifies the Pareto map propagated correctly, that the concept map's adjacent topics actually appear in `01` and `08`, that there are exactly 10 interview questions, and that internals matches the depth bar.

## Install

```bash
# Project-scoped (recommended)
mkdir -p .claude/skills
git clone https://github.com/YOUR_FORK/claude-skill-system-learn .claude/skills/_system-learn-source
ln -s _system-learn-source/skills/system-learn .claude/skills/system-learn

# Or user-scoped
mkdir -p ~/.claude/skills
git clone https://github.com/YOUR_FORK/claude-skill-system-learn ~/.claude/skills/_system-learn-source
ln -s _system-learn-source/skills/system-learn ~/.claude/skills/system-learn
```

Then in Claude Code:

```
/system-learn ring buffer
```

## Quick start

Try it on a topic you know:

```
/system-learn lock-free spsc queue
/system-learn tcp congestion control
/system-learn mcp protocol
/system-learn cuda warp scheduling
/system-learn pid controller tuning            # control engineering — non-software topic
/system-learn elliptic curve cryptography      # math + crypto
```

The skill triggers on `/system-learn <topic>` or any of: "systematically learn X", "deep dive on X", "prepare for an interview on X", "study guide for X", "teach me X end-to-end".

Before generating, the skill will show you a **concept map** of what it thinks the full landscape of the topic looks like — including things you didn't name. This is your chance to add or remove items. Once you confirm, it derives the Pareto map (vital / important / niche / deprecated) and writes the package.

For the mock interview mode, use:

```
/system-learn quiz me on ring buffers       # interactive — live grading
/system-learn give me Q&A on tls handshake  # non-interactive — appends to qa.md
```

## Customize

The skill ships with sensible defaults. Project-specific overrides via your `CLAUDE.md`:

- **Pin a code language** (e.g. always Rust for systems topics).
- **Pin an audience level** (e.g. always senior — skip prerequisites refreshers).
- **Custom output path** (e.g. `./study/<topic-slug>/` instead of cwd).
- **Frontmatter** for note-taking apps that consume YAML.

## Repo layout

```
claude-skill-system-learn/
├── README.md
├── LICENSE
├── CHANGELOG.md
├── VERSION
├── skills/
│   └── system-learn/
│       ├── SKILL.md
│       └── references/
│           ├── file-templates.md     # per-file content spec
│           ├── depth-examples.md     # six worked shallow-vs-deep examples (5 software + 1 non-software)
│           ├── orchestration.md      # Producer A / Producer B / QC prompts
│           ├── math-rendering.md     # math delimiter rules (when packages contain equations)
│           └── qa-template.md        # Mode 2 non-interactive Q&A append format
└── examples/
```

## Who this is for

Anyone preparing for technical interviews where breadth-and-depth matter — staff / senior SWE roles, systems-heavy roles, infra / SRE / kernel / driver / compiler positions, ML systems engineering, security engineering. Also useful as a structured way to learn a new technical area you'll need to work in.

If you want a one-paragraph explanation of a topic, this skill is the wrong tool — just ask Claude directly.

## License

MIT. See [LICENSE](LICENSE).
