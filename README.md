# The Repository Context Layer

*The Missing Layer of Agentic Software Development* — Pavel Kerbel

A short paper proposing the **Repository Context Layer**: a version-controlled, human-readable context store that lives alongside the codebase and serves as the authoritative operating context for AI agents working in it. Agents consult it before planning and update it after executing, under human review.

> Git stores what changed; Repository Context stores what the project knows.

- 🎓 **[Research paper (preprint, PDF)](https://github.com/kerbelp/context-md/blob/main/whitepaper/repository-context-layer-paper.pdf)** — pre-registered evaluation on SWE-bench Verified: +14.6 pp resolve on constraint-sharing tasks, −32% tokens per resolved task, and a capability-gradient result for context authorship. Replication package: [kerbelp/context-md](https://github.com/kerbelp/context-md/tree/main/experiment).
- 📄 [Manifesto (PDF)](context-md-manifesto.pdf) · 🌐 [HTML](context-md-manifesto.html) — the original position paper

The default implementation — a single `context.md` file with a minimal spec and example — lives at [kerbelp/context-md](https://github.com/kerbelp/context-md).

© 2026 P. Kerbel. Freely available.
