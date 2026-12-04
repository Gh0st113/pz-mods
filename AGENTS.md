# AGENTS.md — pz-mods

Short map for coding agents (Claude Code, Codex, Gemini, others). The real rules live in the existing docs: read them first.

- **What it is**: Project Zomboid (Build 42) mods, one subfolder per mod. Overview and mod list: `README.md`.
- **Structure, translations, contributions**: `CONTRIBUTING.md` (B42 layout `<Mod>/42/...`, JSON translations).
- **Testing in game**: `TESTING.md` and `deploy-test.ps1` (test under a different mod `id`, so that a Workshop copy
  cannot shadow the local one). Local install: `deploy.ps1`.
- **What is live**: `RELEASES.md` is the single source of truth for the version published on the Steam Workshop.
- **Public repository**: never commit personal data, paths outside the repo or Steam credentials.
