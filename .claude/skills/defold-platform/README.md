# Defold platform skills (vendored)

These skills are vendored from
[`indiesoftby/defold-agent-config`](https://github.com/indiesoftby/defold-agent-config)
(commit `da5bd18` at time of vendoring, 2026-05-03). Upstream license is CC0
1.0 Universal — see `UPSTREAM_LICENSE.md`.

We **own this bundle**. We do not track upstream. If something here is wrong
for our project, fix it in place and commit. If a fix is generally useful,
consider opening a PR upstream after our copy stabilizes.

## What's here

Each subdirectory is one skill, with `SKILL.md` as the entry point and an
optional `references/` folder containing engine-surface reference material
(Protobuf schemas, script API summaries, etc.) the skill links into.

- `defold-api-fetch/` — looking up the Defold runtime API
- `defold-assets-search/` — searching the official Defold assets list
- `defold-docs-fetch/` — fetching official manuals and tutorials
- `defold-examples-fetch/` — pulling example projects and snippets
- `defold-native-extension-editing/` — writing/editing native extensions
- `defold-project-build/` — building, bundling, hot-reload-to-device
- `defold-project-setup/` — `game.project`, dependencies, project bootstrap
- `defold-proto-file-editing/` — editing `.go` / `.collection` / `.atlas` /
  `.gui` / `.tilemap` Protobuf text files
- `defold-scripts-editing/` — `.script` / `gui_script` / `render_script` /
  `editor_script` patterns
- `defold-shaders-editing/` — Defold's GLSL shader format
- `defold-skill-maintain/` — meta-skill: how to maintain skills in this bundle
- `monarch-screen-setup/` — Monarch screen-stack library setup
- `xmath-usage/` — `xmath` math helper library usage

## When to use these vs `boss-spa/` skills

- **Engine surface** (file format, API, build) — read here.
- **Game-design pattern** (cards, state machines, conversion choreography) —
  read `../boss-spa/`.

If a task touches both (e.g. "add a new staff card"), read the boss-spa skill
first; it will tell you which platform skill to consult for the editing
mechanics.
