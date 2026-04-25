# Math rendering — cross-renderer compatibility

Some learning-package files include equations (memory ordering, congestion control, key derivation, complexity analysis, ML loss functions). These rules make those equations render correctly across the major Markdown surfaces: GitHub, KaTeX/MathJax viewers, popular Markdown editors, Markdown-aware note-takers.

## Rule 1 — Inline math: plain `$...$`

```markdown
The latency is bounded by $L = \alpha + \beta n$, where $n$ is the message size.
```

Renders correctly in most modern Markdown editors and KaTeX/MathJax-based viewers.

**Known caveat — GitHub:** GitHub's GFM emphasis pass runs *before* the math pass. Inline math containing `_{...}` (subscripts) renders mangled — GFM eats the `_` for emphasis. Inline math without subscripts renders fine on GitHub. There is **no inline form that wins on every renderer**: backtick `` $`...`$ `` fixes GitHub but breaks editors; `\_`-escapes fix GitHub only; `\sb` fails everywhere. We accept the GitHub-with-subscripts loss; it's the least-bad equilibrium.

If your output's primary surface is GitHub-only and inline subscripts matter, use display blocks instead.

## Rule 2 — Display math: always multi-line with blank lines

Opening `$$` on its own line, content, closing `$$` on its own line. Blank line before and after. **Blank line between consecutive blocks.**

```markdown
The CUBIC window grows as a cubic function of time:

$$
W_{\text{cubic}}(t) = C \cdot (t - K)^3 + W_{\max}
$$

After a loss, the inflection time $K$ resets:

$$
K = \sqrt[3]{\frac{W_{\max} \cdot \beta}{C}}
$$
```

**Do NOT use single-line `$$...$$`** (e.g. `$$x = y$$`). Some editors break on the single-line form.

## Rule 3 — `<` and `>` inside math: always `\lt` / `\gt`

Never write `\sum_{t<i}` or `\prod_{k>0}`. GitHub's preprocessor runs HTML sanitization *before* MathJax/KaTeX:

- `<i` looks like the start of an HTML tag.
- The sanitizer chews through the matching `>`.
- The math engine sees a broken expression — typical error: *"Extra open brace or missing close brace"*.

`\lt` and `\gt` render identically and dodge the preprocessor entirely.

```markdown
Wrong (breaks on GitHub):

$$
P(\text{collision}) = 1 - \prod_{k<n} \left(1 - \frac{k}{H}\right)
$$

Right (works everywhere):

$$
P(\text{collision}) = 1 - \prod_{k\lt n} \left(1 - \frac{k}{H}\right)
$$
```

This applies inside both `$...$` and `$$...$$`. It does NOT apply outside math.

## Rule 4 — Avoid LaTeX features renderers don't support

KaTeX is more permissive than MathJax in some places, less in others; GitHub uses MathJax. Safe choices:

- `\mathbb{R}`, `\mathcal{N}`, `\mathbf{x}`, `\mathrm{tr}` — universal.
- `\frac`, `\sum`, `\prod`, `\int`, `\sqrt` — universal.
- `\begin{aligned}...\end{aligned}` inside `$$` blocks — better than `eqnarray`.
- `\text{...}` — for words inside math.

Avoid:

- `\eqref`, `\label`, `\tag` — inconsistent across renderers.
- Custom `\newcommand` definitions in mid-document — render only in some viewers.
- Multi-line equations split with raw `\\` outside an `aligned` environment — fragile.

## Rule 5 — Symbols in words

Even when an equation renders correctly, accompany it with a one-line decode of every symbol the reader hasn't seen yet. This is *especially* important for inline math on GitHub, where subscripts may render mangled.

> The throughput is $T = B / R$, where $B$ is the bandwidth-delay product (bytes the network can hold in flight) and $R$ is the round-trip time.

## Quick reference

| Want | Write | Avoid |
|---|---|---|
| Inline math | `$x = y$` | `\(x = y\)`; backtick-wrapped |
| Display math | `$$\n...\n$$` (multi-line, blanks around) | `$$x=y$$` (single-line) |
| Less-than in math | `\lt` | `<` |
| Greater-than in math | `\gt` | `>` |
| Aligned multi-line | `\begin{aligned}...\end{aligned}` inside `$$` | bare `\\` |
| Two display blocks back-to-back | blank line between `$$` blocks | adjacent blocks |
