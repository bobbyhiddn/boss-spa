# AGENTS.md

This is **Boss Spa**, a Defold/Lua idle game.

Read `CLAUDE.md` for current focus. Skills live in `.claude/skills/`.

Architecture follows the four-layer pattern: **primitives → components → systems → skills**.

- `main/entities/*.go` — primitives (game-object templates)
- `main/components/*.script` — single-concern Lua behaviors
- `main/systems/*.lua` — module-level singletons
- `.claude/skills/` — markdown teaching the agent how to extend each layer

Two skill subfolders:

- `.claude/skills/defold-platform/` — vendored from `indiesoftby/defold-agent-config`. Defold-engine pain. Don't modify unless something is actively wrong.
- `.claude/skills/boss-spa/` — fresh, project-specific patterns. This is where new game-design knowledge goes.

When you start a task: read `CLAUDE.md`, then read whichever skills the task names.
When you finish a task: small, semantically clean commit. One concept per commit.
