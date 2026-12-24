# Agent memory documentation layout: plan

Spec: `docs/superpowers/specs/2026-12-24-agent-memory-docs-design.md`.
Executed inline, in one session, without subagents.

1. Remove `docs/raw/`, `docs/wiki/`, and `docs/schema/`.
2. Create `docs/README.md`, `docs/roadmap.md`, `docs/discussions/`, and the six
   pages in `docs/agent-memory/`.
3. Merge `AGENTS.md` into `CLAUDE.md`, remove it, and read the capabilities
   table from `CLAUDE.md` in the hook. Update the directory contract and add the
   agent memory and single-session rules. Keep adjacent backticked cells out of
   every table but the capabilities table, because the hook parses that shape.
4. Update `README.md` to match, and add `src/.gitkeep`.
5. Verify: no reference to the removed paths outside `docs/superpowers/`, no
   content from the earlier project, all relative links resolve, and the hook
   still matches only the `*.go` row.
