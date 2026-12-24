# Agent memory documentation layout: plan

Spec: `docs/superpowers/specs/2026-12-24-agent-memory-docs-design.md`.
Executed inline, in one session, without subagents.

1. Remove `docs/raw/`, `docs/wiki/`, and `docs/schema/`.
2. Create `docs/README.md`, `docs/roadmap.md`, `docs/discussions/`, and the six
   pages in `docs/agent-memory/`.
3. Merge `AGENTS.md` into `CLAUDE.md` and remove it. Update the directory
   contract and add the agent memory and single-session rules.
4. Prune `.claude/` to `settings.json`, and remove the hook entry from it.
5. Update `README.md` to match, and add `src/.gitkeep`.
6. Verify: no reference to removed paths outside `docs/superpowers/`, no content
   from the earlier project, and all relative links resolve.
