---
name: card-pattern
description: Use when adding a new staff card (any character that becomes a hireable, animated card on a station). Covers the StaffCard frame, portrait slot, name plate, animation timing, and registration in the spawn/employment systems.
---

# Card pattern — adding a new staff card

A "staff card" is the white-bordered, slightly-bouncing card visual that
represents every employable character at a station. Suds, Helena, every
miniboss-promoted-to-staff — all of them follow this pattern. Get this right
once and every future card composes the same way.

## When to use this skill

- Adding a brand-new staff character (e.g. "add Helena").
- Promoting a converted boss into a staff card (`conversion-pipeline.md`
  hands off to this skill at the end of the choreography).
- Reskinning an existing card with a new portrait, name plate, or
  relationship-tier visual upgrade.

## File map

The complete set of files a new staff card touches:

| Path                                                | Purpose                                      |
|-----------------------------------------------------|----------------------------------------------|
| `main/entities/staff_card.go`                       | The primitive. Don't edit — instance from it. |
| `main/components/card_frame.script`                 | Card border, shadow, bounce wiring.          |
| `main/components/bouncer.script`                    | Card-juice animation. Reused across cards.   |
| `main/components/relationship.script`               | Per-character multiplier + tier visuals.     |
| `main/components/dialogue.script`                   | Idle line emission.                          |
| `main/atlases/staff_cards.atlas`                    | Where every card portrait is registered.     |
| `main/gui/staff_card_overlay.gui`                   | Name plate text + relationship pip overlay.  |
| `main/content/customers/<name>.lua`                 | Per-character config: portrait id, name, ladder kind, relationship key, dialogue pool key. |
| `main/systems/avatar_atlas.lua`                     | Adds the new portrait to the runtime atlas.  |
| `main/systems/floor_director.lua`                   | Registers the card on the floor that owns it. |

If a path doesn't exist yet (e.g. `staff_card.go`), read
`../defold-platform/defold-proto-file-editing/SKILL.md` for the file format
and create it mirroring `customer.go`.

## Naming conventions

- **Card content key:** snake_case file name. `helena.lua`, `suds.lua`. The
  file's basename is the canonical id used everywhere — atlas frame, dialogue
  pool key, save-state relationship key. Don't rename it once shipped; save
  files reference it.
- **Portrait atlas frame:** `card_<name>` (e.g. `card_helena`). The
  `card_` prefix is what `avatar_atlas.lua` uses to discover staff portraits
  vs other art.
- **Animation timing slot:** every card declares `bounce_phase` in seconds in
  its content table so a row of cards can be phase-offset rather than
  bouncing in lockstep. Phases of 0, 0.13, 0.27 read as "alive but not
  synchronized."

## Code template — content table

Create `main/content/customers/<name>.lua`:

```lua
-- main/content/customers/helena.lua
return {
    id           = hash("helena"),
    display_name = "Helena",

    -- Card visuals
    portrait     = hash("card_helena"),    -- atlas frame id
    name_plate   = "Helena",                -- text shown on the plate
    accent_color = vmath.vector4(0.78, 0.55, 0.92, 1.0),

    -- Animation
    bounce_amplitude = 4.0,        -- pixels
    bounce_frequency = 1.4,        -- Hz
    bounce_phase     = 0.13,       -- seconds, offset within a row

    -- Behavior
    ladder_kind   = hash("monster"),       -- or hash("adventurer") for converts
    dialogue_pool = hash("helena_idle"),
    relationship  = {
        key            = hash("helena"),
        multiplier_max = 2.5,
        gift_accepts   = { hash("flower"), hash("book") },
    },

    -- Where she works
    home_station_kind = hash("front_desk"),
}
```

## Code template — registering on a floor

Edit `main/systems/floor_director.lua` (or the floor's content table; the
director will pick it up automatically):

```lua
-- main/content/floors/floor_1.lua
return {
    id          = hash("floor_1"),
    capacity    = 4,
    staff_cards = {
        hash("suds"),
        hash("helena"),         -- <- new card lives here
    },
    -- ...
}
```

`floor_director.lua` reads this list at floor-init time and spawns one
staff_card primitive per entry, passing the content key as a property.

## Step-by-step procedure

1. **Add the portrait art.** Drop the PNG in `assets/avatars/`. Add a frame
   entry named `card_<name>` to `main/atlases/staff_cards.atlas`. See
   `../defold-platform/defold-proto-file-editing/references/atlas.md` for the
   atlas Protobuf format.
2. **Write the content table.** `main/content/customers/<name>.lua`, mirror
   the template above. Pick a `bounce_phase` that's not already used on the
   same floor (rotate through 0.0, 0.13, 0.27, 0.41).
3. **Register on the floor.** Add the id to the floor's `staff_cards` list.
4. **Add the dialogue pool.** Create `main/content/dialogue/<name>_idle.lua`
   with at least 8 lines per mood (calm, busy, nervous). Future skill
   `dialogue-pools.md` will codify this; until it's written, mirror Suds's
   pool.
5. **Add the relationship key to the save schema.** Open `main/systems/save_system.lua`
   and add the character's id to the `relationship_keys` list so the save
   file persists their multiplier. Until `save-schema.md` exists, ask before
   touching this — schema migration is a one-way door.
6. **Test by editor preview.** Boot the project, open Floor 1, confirm the
   new card renders with portrait + name plate + bounce. Tap it for a
   dialogue line.
7. **Commit in two pieces:** (a) the art + atlas entry, (b) the content
   table + floor registration. Saves blame history clean.

## Animation timing reference

The card juice budget for a row of three cards:

| Card index | bounce_phase (s) |
|------------|------------------|
| 0          | 0.00             |
| 1          | 0.13             |
| 2          | 0.27             |

If you need a fourth, use 0.41 — it's golden-ratio-ish offset and stays
visually irregular.

The `bouncer.script` reads `bounce_amplitude`, `bounce_frequency`, and
`bounce_phase` as `go.property` values set by the coordinator at spawn time.
Don't hardcode them in the script.

## Relationship-tier visual upgrade (preview)

When relationship rises past tier 2, the card frame swaps its border art for
a richer variant (gold trim at tier 3, animated trim at tier 4). The frame
swap is driven by `card_frame.script` listening for
`hash("relationship_tier_changed")` from `relationship.script`. Full pattern
will live in `relationship-tiers.md`. For now, do not author tier-3+ frames
until that skill exists.

## Common mistakes

- **Forgetting to add the portrait to the atlas.** The card spawns with a
  pink "missing" texture and the editor logs `texture not found`. Fix:
  step 1 above is non-optional.
- **Reusing a `bounce_phase` already in use on the same floor.** Cards
  bouncing in lockstep look like a single object on a string. Always rotate
  phases.
- **Hardcoding character data in `card_frame.script`.** All per-character
  data lives in the content table. Components are reusable; if you find
  yourself adding `if name == "helena"` to a component, stop and refactor
  into the content table.
- **Calling sibling components directly via `go.set` or function calls.**
  Defold uses message passing. Use `msg.post("#target", "msg_id", payload)`.
  See `../defold-platform/defold-scripts-editing/SKILL.md`.
- **Skipping save-schema registration.** The card renders fine without it,
  but its relationship multiplier resets on every launch. Catch this in the
  editor preview by closing and reopening — multiplier should persist.
- **Editing `staff_card.go` to wire a per-character behavior.** That file
  is a primitive; it must stay character-agnostic. New behavior goes in a
  component or in the content table.
- **Naming the content file something other than the canonical id.** If
  `helena.lua` declares `id = hash("hel")`, the atlas frame won't match,
  the save key won't match, and dialogue pool resolution will silently miss.
  File basename == `display_name:lower()` minus spaces == `id` hash source.

## Related skills

- `state-machine.md` — the four-state ladder driving the customers this card
  serves.
- `conversion-pipeline.md` — the choreography that promotes a converted boss
  into a staff card and hands off to this skill.
- `relationship-tiers.md` (planned) — the card-frame visual upgrades tied to
  relationship depth.
- `../defold-platform/defold-proto-file-editing/SKILL.md` — atlas, .go,
  .collection editing mechanics.
- `../defold-platform/defold-scripts-editing/SKILL.md` — `.script` patterns,
  message passing, `go.property`.
