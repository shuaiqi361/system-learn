# Examples

A full 9-file `/system-learn` package runs to several thousand words. Rather than ship a synthesized "example package" here, this directory contains a single illustrative `00-overview.md` that shows what the entry-point file looks like across the topic-class rubric — the Pareto map, the file index, the suggested reading order.

To see a complete package on a topic of your choice, run the skill itself:

```
/system-learn tls 1.3 handshake
/system-learn lock-free spsc queue
/system-learn mcp protocol
/system-learn b+ tree
```

The skill will check in with you on the Pareto map (the highest-leverage step), then dispatch the two-producer + QC orchestration to write the 9 files.

## What's here

- `tls-1.3-handshake-learning-package/00-overview.md` — illustrative overview file showing structure, Pareto map, and file index.
