# OpenSourceOps skills

[Harness local checks](skills/harness-local-checks/SKILL.md) helps a coding agent select and run repository-defined checks before commit. It can read Harness CI context through the CLI or MCP when needed.

## Try it in Codex

Copy the entire `skills/harness-local-checks` directory into `.agents/skills/` in your checkout. Open a fresh Codex session there and ask:

> Check my uncommitted changes. Fix any failure this change introduced, rerun the same check, and tell me what still needs CI.
