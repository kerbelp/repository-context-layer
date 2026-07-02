# The Repository Context Layer

*The Missing Layer of Agentic Software Development* — Pavel Kerbel

A short paper proposing the **Repository Context Layer**: a version-controlled, human-readable context store that lives alongside the codebase and serves as the authoritative operating context for AI agents working in it. Agents consult it before planning and update it after executing, under human review.

> Git stores what changed; Repository Context stores what the project knows.

- 📄 [context-md-manifesto.pdf](context-md-manifesto.pdf)
- 🌐 [context-md-manifesto.html](context-md-manifesto.html)

The default implementation — a single `context.md` file with a minimal spec and example — lives at [kerbelp/context-md](https://github.com/kerbelp/context-md).

© 2026 P. Kerbel. Freely available.
