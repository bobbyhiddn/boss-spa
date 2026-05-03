# Boss Spa project skills

Project-specific skills for this game. Each file is a focused operational
instruction set teaching the agent how to do **one** extension pattern in
this codebase, with code templates, naming conventions, file path references,
and a "common mistakes" section.

The contract for skills here:

- Under 500 lines each.
- One concern per skill. If a skill is straddling concerns, split it.
- Reference existing files by path so the agent can mirror.
- End with a "Common mistakes" section that lists the recurring traps.
- Stay operational — these are not design docs. Design lives in `docs/`.

For Defold-engine-level skills (API lookup, GUI Protobuf editing, atlas
editing, native extensions), see `../defold-platform/`. Those are vendored
from `indiesoftby/defold-agent-config` and are the reference for the
Defold platform surface.

## Skills authored

- `card-pattern.md`
- `state-machine.md`
- `conversion-pipeline.md`

## Skills planned (write before touching the feature)

- `floor-progression.md`
- `avatar-atlas.md`
- `save-schema.md`
- `minigame-framework.md`
- `dialogue-pools.md`
- `relationship-tiers.md`
