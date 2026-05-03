---
name: conversion-pipeline
description: Use when implementing or editing the raid-form to staff-form transformation choreography for converted adventurers and bosses. Covers the assembly-disassembly sequence (plume, helm, arms, torso, legs, fold), timing curves, and the boss-tenant promotion question.
---

# Conversion pipeline — raid-form to staff-form

When an adventurer reaches `blissful` and the conversion criteria fire, they
**transform** into staff. This isn't a fade-cut; it's a deliberate, slightly
ceremonious choreography that sells the central design fantasy: hostile
visitors becoming hosts. The same pipeline plays in two scopes:

- **Adventurer → staff card** at any floor.
- **Boss → next-floor host** when a floor's boss reaches `blissful` (with the
  open question of whether to promote them down a floor or retain them as
  staff at the current floor — see "The promotion question" below).

This skill codifies the choreography so every conversion has the same beats.

## When to use this skill

- Implementing or editing `main/components/conversion_animator.script`.
- Adding a new convertible adventurer class whose disassembly sequence
  differs visually (e.g. mage robe folds differently than a knight's plate).
- Tuning the timing curve.
- Wiring a converted character into the staff_card pipeline (this skill
  hands off to `card-pattern.md`).

## The choreography — six beats

The conversion plays in six sequential beats. Each beat is tweenable; the
default tween is ease-in-out cubic with the durations below. Total duration
is ~3.6 seconds — long enough to feel ceremonial, short enough not to stall
gameplay.

| # | Beat   | Default duration | What animates                                          |
|---|--------|------------------|--------------------------------------------------------|
| 1 | plume  | 0.30s            | Helmet plume / hood lifts off, drifts upward, fades.   |
| 2 | helm   | 0.40s            | Helm splits, halves rotate outward, drop to ground.    |
| 3 | arms   | 0.50s            | Weapon falls. Gauntlets unfasten. Sleeves un-armor.    |
| 4 | torso  | 0.60s            | Cuirass unhooks, opens, slides off-screen.             |
| 5 | legs   | 0.50s            | Greaves clatter. Stance widens, then settles soft.     |
| 6 | fold   | 1.30s            | Body folds into card frame. Card border draws in. Plate writes name. |

Total: 3.60s. Tune individual beats per class — a mage's `helm` beat is
shorter (no plume, no halves) but the `torso` beat is longer (long robe
folds take more frames).

The **fold** beat is the only one that's character-dependent rather than
class-dependent. Every fold ends with the same card-frame outcome. The
contents of the fold (the silhouette mid-collapse) come from the character's
specific portrait.

## File map

| Path                                                | Purpose                                       |
|-----------------------------------------------------|-----------------------------------------------|
| `main/components/conversion_animator.script`        | Drives the six-beat tween sequence.           |
| `main/components/lib/conversion_curves.lua`         | Per-class duration tables + tween easings.    |
| `main/atlases/conversion_pieces.atlas`              | Detached-piece sprites (helm halves, plume, weapon). |
| `main/content/adventurers/*.lua`                    | Per-class config: which pieces detach, sprite refs. |
| `main/systems/floor_director.lua`                   | Decides post-conversion placement (this floor or next). |
| `main/components/card_frame.script`                 | Receives the converted character at the end.  |

## Code template — driving the sequence

`main/components/conversion_animator.script` (sketch):

```lua
go.property("class", hash("squire"))   -- adventurer class id
go.property("portrait", hash("portrait_squire_a"))

local CURVES = require("main.components.lib.conversion_curves")

local function tween(self, beat_name, duration, on_done)
    -- Drive the beat. Each beat resolves a registered animation closure
    -- from the curves table.
    CURVES[beat_name](self, duration, on_done)
end

local function play_sequence(self)
    local seq = CURVES.sequence_for(self.class)  -- list of {beat, duration}
    local i = 1
    local function next_beat()
        if i > #seq then
            msg.post(".", "conversion_complete",
                     { class = self.class, portrait = self.portrait })
            return
        end
        local b = seq[i]
        i = i + 1
        tween(self, b.beat, b.duration, next_beat)
    end
    next_beat()
end

function on_message(self, message_id, message)
    if message_id == hash("begin_conversion") then
        play_sequence(self)
    end
end
```

The receiver of `conversion_complete` is `floor_director.lua` (system).
That's where the promotion question gets resolved.

## Code template — per-class curves

`main/components/lib/conversion_curves.lua`:

```lua
local M = {}

-- Default sequence used when a class doesn't override.
local DEFAULT = {
    { beat = hash("plume"), duration = 0.30 },
    { beat = hash("helm"),  duration = 0.40 },
    { beat = hash("arms"),  duration = 0.50 },
    { beat = hash("torso"), duration = 0.60 },
    { beat = hash("legs"),  duration = 0.50 },
    { beat = hash("fold"),  duration = 1.30 },
}

local SEQUENCES = {
    -- Mages skip the plume (they wore hoods, already shed in beat 2),
    -- shorten helm, lengthen torso (robes fold slowly).
    [hash("mage")] = {
        { beat = hash("plume"), duration = 0.10 },
        { beat = hash("helm"),  duration = 0.20 },
        { beat = hash("arms"),  duration = 0.50 },
        { beat = hash("torso"), duration = 0.90 },
        { beat = hash("legs"),  duration = 0.40 },
        { beat = hash("fold"),  duration = 1.30 },
    },
}

function M.sequence_for(class)
    return SEQUENCES[class] or DEFAULT
end

-- Beat implementations. Each takes (self, duration, on_done) and runs
-- the actual tweens / particle / sound calls.
M[hash("plume")] = function(self, duration, on_done) ... end
M[hash("helm")]  = function(self, duration, on_done) ... end
-- ...

return M
```

Beat implementations are intentionally not shown in detail — they touch
sprite handles, particles, and audio cues that don't exist yet at scaffold
time. Mirror existing tween patterns in
`../defold-platform/defold-scripts-editing/SKILL.md` when authoring.

## The promotion question

This is the central design question for conversion that the strategy doc
flagged as open.

When a **floor's boss** reaches `blissful`, we have two valid options:

1. **Promote downward (vertical progression).** The boss becomes the *host*
   of the floor below. This is how new floors unlock. The current floor's
   capacity slot opens up; the player gets a new floor to staff.
2. **Retain as staff (horizontal depth).** The boss stays on the current
   floor as a high-tier staff card with strong relationship multipliers,
   and the floor below remains locked until another conversion fills it.

The pillars say "the dungeon is unclearable" — we lean toward option 1
because it produces continuous vertical pressure. But option 2 has a
texture argument: keeping the converted boss on the floor where the player
fought-and-relaxed them feels narratively more grounded.

**Current decision (subject to playtest):** Option 1 by default, with
option 2 as a player choice on a per-boss UI prompt. The prompt reads
"Promote to next floor as host, or keep here as senior staff?" and
records the choice in the save state.

When implementing, the wiring is:

1. `state_machine.script` on the boss posts `hash("conversion_complete")`
   on entering `blissful`.
2. `conversion_animator.script` plays the six beats.
3. On `conversion_animator`'s `conversion_complete`, `floor_director.lua`
   pushes a UI prompt asking the player.
4. The prompt's result writes to save state and routes the converted
   character into either the next floor's `staff_cards` list or the
   current floor's.
5. From here, `card-pattern.md` takes over — the converted character is
   instantiated as a staff card per that skill's procedure.

If the prompt is dismissed without choice (player walks away), default
to option 1 after a 30-second timeout. Don't block the game.

## Step-by-step procedure for a new convertible class

1. **Decide which pieces detach.** Plume? Helm halves? Cape? Weapon? List
   them in the class's content table at
   `main/content/adventurers/<class>.lua`.
2. **Add the detached-piece sprites** to `main/atlases/conversion_pieces.atlas`.
3. **Override the sequence** in `conversion_curves.lua` if the durations
   differ from default. Otherwise rely on `DEFAULT`.
4. **Implement any class-specific beat overrides.** The default
   beat closures (`M[hash("plume")]`, etc.) handle the generic case
   from sprite metadata. If the class needs a unique tween (e.g. the
   archer's bow ribbons), add a class-specific beat function.
5. **Test in editor preview.** Trigger conversion manually via debug
   menu. Watch the full sequence. Verify the card_frame appears at the
   end and the staff card spawns correctly per `card-pattern.md`.
6. **Commit per beat group:** sprites in one commit, content table +
   sequence override in another. Future blame stays readable.

## Common mistakes

- **Letting beats overlap.** The sequence is intentionally serial. If you
  schedule beats in parallel for a "snappier" feel, the silhouette mid-
  conversion reads as a jumble. The serial cadence IS the ceremony.
- **Skipping the fold beat.** The fold is what produces the card frame;
  without it, the converted character stands awkwardly on the spa floor.
  Fold is non-optional.
- **Using `go.delete()` mid-sequence.** Don't delete the raid-form
  primitive until after `fold` completes. The animator needs the source
  transform throughout. Delete in the `conversion_complete` handler in
  `floor_director.lua` AFTER the staff card factory.create succeeds.
- **Hardcoding piece sprites in the script.** Pieces come from the
  adventurer's content table. The animator reads the table; it doesn't
  know what a "squire helm" looks like.
- **Forgetting the audio layer.** Each beat has a paired sfx (`plume_lift.wav`,
  `helm_split.wav`, `arms_clatter.wav`, etc.). Wire `audio_director.lua`
  cues from the beat closures, not from the script directly. If audio
  isn't authored yet, leave a TODO; don't ship silent.
- **Promoting a non-boss adventurer to the next floor.** Only floor
  bosses promote downward. Regular adventurer conversions always become
  staff at the current floor (or the floor whose pool they belonged to).
  The promotion prompt should not appear for non-bosses.
- **Letting the prompt block forever.** If the player has stopped
  interacting, the 30-second timeout resolves to default (promote down).
  Always have the timeout. Players walk away from phones.

## Related skills

- `state-machine.md` — the trigger that fires conversion.
- `card-pattern.md` — what to do with the converted character at the end.
- `floor-progression.md` (planned) — the boss-converts-then-descends
  mechanic in full detail.
- `../defold-platform/defold-scripts-editing/SKILL.md` — script lifecycle
  and tween patterns.
- `../defold-platform/defold-proto-file-editing/references/atlas.md` —
  atlas authoring for the detached-piece sprites.
