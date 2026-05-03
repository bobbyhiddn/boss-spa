# Skill authoring guide

Skills are markdown files under `.claude/skills/`. They teach the agent how to
extend the codebase without rediscovering the architecture every session.

## What a skill is

- An **operational** instruction set. Not a design doc. Not API reference.
- Scoped to **one** extension pattern. "How to add a new staff card" is one
  skill. "How to wire IAP" is a different skill, even if both touch the shop.
- Under **500 lines**. If you go past 500, split it.
- Mirrors **existing files** by path. The agent should be able to copy-modify
  rather than design from scratch.

## What a skill contains

1. **Purpose** — one sentence, "use this skill when…".
2. **File map** — every file the task touches, by absolute path.
3. **Naming conventions** — the rules for IDs, hashes, content keys.
4. **Code template** — copy-paste-modify examples.
5. **Step-by-step procedure** — the task as an ordered list.
6. **Common mistakes** — the recurring traps. Read this first when retrying
   a failed task.
7. **Related skills** — sibling skills the agent may need to read for context.

## Where skills live

- `.claude/skills/defold-platform/` — vendored from `indiesoftby/defold-agent-config`.
  Defold-engine surface (API lookup, .gui Protobuf, .atlas editing, native
  extensions, hot reload, build/bundle). Don't modify unless something is
  actively wrong; we own the bundle but treat it as platform.
- `.claude/skills/boss-spa/` — fresh, project-specific. Game-design knowledge.
  This is where new mechanics get codified for the agent.

## Authoring workflow

1. Identify the pattern. If you've done a thing twice, write a skill before
   the third time.
2. Mirror an existing skill's structure. Don't reinvent the layout.
3. Write the **Common mistakes** section last, drawn from what actually went
   wrong while implementing the pattern the first two times.
4. Add the new skill to `CLAUDE.md`'s "Skills authored" list.
5. Commit the skill in its own commit, separate from any code that uses it.

## When to update an existing skill

- Pattern changed and the skill would now mislead. Update inline.
- A common mistake appeared that wasn't in the section. Append it.
- The skill grew past 500 lines. Split into siblings, link them in
  "Related skills".

## When NOT to write a skill

- The pattern is one-off and won't be repeated. Write a code comment instead.
- The knowledge is engine-level and would belong in `defold-platform/`.
  Open an issue upstream rather than forking the bundle.
