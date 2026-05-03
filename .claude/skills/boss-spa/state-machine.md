---
name: state-machine
description: Use when adding or editing the comfort-state behavior of any customer or adventurer, or when introducing a new state-modifier customer type. Covers the four-state ladder, the monster vs adventurer asymmetry on the middle state, and the multi-track machine pattern for boss creatures.
---

# State machine — the four-state ladder

Every customer in Boss Spa rides a four-state comfort ladder. The states drive
the aura icon, sprite tint, body language, dialogue mood selection, and
income contribution. The ladder is one of the three game design pillars — get
this wrong and the game stops being about peace-through-relaxation.

## When to use this skill

- Implementing or editing `main/components/state_machine.script`.
- Adding a new customer type that follows a vanilla ladder (most cases).
- Adding a new **state-modifier** customer type whose presence shifts other
  customers' states (boss creatures with multi-track machines).
- Debugging a soft-lock where a customer is stuck and won't progress.

## The four states

Both factions use four conceptual states with a deliberate asymmetry on the
middle state:

| Position | Monster ladder      | Adventurer ladder   | Aura icon       | Sprite tint     |
|----------|---------------------|---------------------|-----------------|-----------------|
| 0 (bottom)| `tense`            | `tense`             | red exclamation | desaturated red |
| 1 (mid)  | `uncomfortable`     | `confused`          | yellow squiggle | warm yellow     |
| 2 (high) | `relaxed`           | `relaxed`           | blue droplet    | cool blue       |
| 3 (top)  | `blissful`          | `blissful`          | gold sparkle    | gold-warm       |

The **middle state asymmetry** is the design hook:

- Monsters are tense because they expect violence and don't believe in spas.
  As they thaw they become *uncomfortable* — physically out of their element
  but no longer braced for combat. The middle-state body language is hunched
  shoulders, suspicious peeks at the staff.
- Adventurers are tense because they're still in raid mode, drawn weapon,
  scanning for threats. As staff disarms them they become *confused* — the
  weapons get put down but they have no idea what happens next. The
  middle-state body language is wide-eyed, weapon set aside, looking around
  for instructions.

Both converge on `relaxed` and `blissful` so the income/conversion logic
downstream doesn't have to branch. The asymmetry is purely on visual + dialogue
treatment of the middle state.

## The invariant

**The ladder never skips a state upward.** Going from `tense` to `relaxed`
is a soft-lock if it happens — the aura icon misreads, the dialogue pool
selects wrong-mood lines, and the conversion pipeline never triggers because
it expects a clean traversal.

Skipping **downward** is allowed. A threat arriving (raid_director posts
`hash("threat_arrived")`) can drop a `blissful` customer back to `tense`
in one transition. That's the dispersal-on-threat pattern; queue members
scatter.

State changes are emitted as messages, not function calls. Any sibling that
needs to react listens for `hash("state_changed")` with `{ from, to }`.

## File map

| Path                                           | Purpose                                       |
|------------------------------------------------|-----------------------------------------------|
| `main/components/state_machine.script`         | The component itself.                         |
| `main/components/lib/state_ladders.lua`        | Ladder definitions, keyed by `ladder_kind`.   |
| `main/components/aura_indicator.script`        | Listens for state changes, paints the icon.   |
| `main/components/service_consumer.script`      | Pushes `hash("satisfaction_delta")` events.   |
| `main/systems/raid_director.lua`               | Posts `hash("threat_arrived")` for dispersal. |
| `main/content/customers/*.lua`                 | Per-customer config: `ladder_kind`, modifiers. |

## Code template — ladder definition

`main/components/lib/state_ladders.lua`:

```lua
local M = {}

M[hash("monster")] = {
    states = {
        hash("tense"),
        hash("uncomfortable"),
        hash("relaxed"),
        hash("blissful"),
    },
    -- thresholds expressed as accumulated satisfaction delta needed to
    -- advance from this state to the next. Index matches state position.
    thresholds = { 1.0, 1.5, 2.0, math.huge },
    -- on_threat: target state when raid_director posts threat_arrived.
    -- math.huge for "stay put" (rarely correct).
    on_threat = hash("tense"),
}

M[hash("adventurer")] = {
    states = {
        hash("tense"),
        hash("confused"),
        hash("relaxed"),
        hash("blissful"),
    },
    thresholds = { 1.2, 1.4, 2.0, math.huge },
    on_threat = hash("tense"),
}

return M
```

The thresholds differ between factions — monsters need more work to leave
`tense` (1.0 vs 1.2) but advance through the middle state faster than
adventurers (1.5 vs 1.4 from middle to relaxed). Tune by playtest, not by
spreadsheet.

## Code template — state_machine.script (skeleton)

This is the layout `main/components/state_machine.script` should converge
toward. The current scaffold has TODO markers; this template is what the
TODOs should resolve to.

```lua
go.property("ladder_kind", hash("monster"))
go.property("initial_state", hash("tense"))

local LADDERS = require("main.components.lib.state_ladders")

local function index_of(t, v)
    for i, x in ipairs(t) do if x == v then return i end end
    return nil
end

function init(self)
    self.ladder = LADDERS[self.ladder_kind]
    assert(self.ladder, "no ladder for kind " .. tostring(self.ladder_kind))
    self.state = self.initial_state
    self.satisfaction = 0
    msg.post("#aura_indicator", "state_changed",
             { from = nil, to = self.state })
end

local function transition(self, target)
    local from = self.state
    if from == target then return end
    self.state = target
    self.satisfaction = 0
    msg.post("#aura_indicator", "state_changed", { from = from, to = target })
    msg.post(".",              "state_changed", { from = from, to = target })
end

function on_message(self, message_id, message, sender)
    if message_id == hash("satisfaction_delta") then
        self.satisfaction = self.satisfaction + (message.amount or 0)
        local idx = index_of(self.ladder.states, self.state)
        local threshold = self.ladder.thresholds[idx]
        if self.satisfaction >= threshold and idx < #self.ladder.states then
            transition(self, self.ladder.states[idx + 1])
        end
    elseif message_id == hash("threat_arrived") then
        transition(self, self.ladder.on_threat)
    elseif message_id == hash("force_state") then
        transition(self, message.state)
    end
end
```

This is the **vanilla** machine. State-modifier customers extend, not replace,
this pattern (see below).

## State-modifier customers (multi-track machines)

Some customer types modify *other* customers' states by their mere presence.
A grumpy ogre nearby can drop adventurers from `confused` to `tense`. A
calming aura priestess accelerates everyone within 100 pixels.

These are NOT special-cased in `state_machine.script`. They're regular
state machine bearers PLUS an extra component that posts deltas to nearby
state machines. The pattern:

1. Add a sibling component `aura_emitter.script` to the modifier customer's
   primitive. It periodically queries nearby customers (collisionobject
   trigger or `physics.raycast`) and posts `hash("satisfaction_delta")`
   with a negative or positive `amount` to each.
2. The receiving state machines transition normally. They don't know they're
   being modified.
3. The visual indicator that "this customer is being affected by an aura" is
   the receiver's job — `aura_indicator.script` can render an inbound-arrow
   overlay if it sees deltas with a `source` field set.

This composition rule preserves the invariant: the state machine itself is
identical for every primitive. Only the inputs differ.

For boss creatures with **truly** multi-track ladders (e.g. a hydra with one
head per state), use multiple state_machine instances on the same primitive
with distinct component ids: `state_machine_head_1`, `state_machine_head_2`,
etc. Each operates independently. A coordinator component reads all of them
to produce an aggregate body-language pose.

## Adding a new vanilla customer type

1. Pick faction. `ladder_kind = hash("monster")` or `hash("adventurer")`.
2. Write the content table at `main/content/customers/<name>.lua` (see
   `card-pattern.md` template).
3. If satisfaction tuning differs from the default ladder thresholds, add
   a new ladder to `state_ladders.lua` rather than overriding inline.
   Naming: `hash("monster_skittish")`, `hash("adventurer_zealot")`. Keep
   the four-state structure.
4. Register on the floor's spawn pool.

Most customers should reuse `hash("monster")` or `hash("adventurer")` as-is.
Don't proliferate ladder kinds unless playtest clearly needs them.

## Adding a state-modifier customer type

1. Make sure the modifier customer ALSO has a vanilla `state_machine.script`
   for itself. They feel comfort too.
2. Add a sibling `aura_emitter.script` component. It owns:
   - radius (pixels)
   - delta sign + magnitude
   - tick interval
   - which `ladder_kind` targets are affected (optional filter)
3. Wire the modifier's content table with these parameters.
4. Test by spawning one modifier near three vanilla customers in editor
   preview. Watch the aura icons converge or diverge as expected.

Do not add modifier-specific logic to `state_machine.script`. The whole
point is keeping the state machine receiver-agnostic.

## Common mistakes

- **Skipping states upward.** A bug somewhere in your transition logic
  jumped tense → relaxed without passing through the middle state. Aura
  icon is wrong, dialogue lines are wrong-mood, conversion pipeline never
  fires. Always advance one state at a time, even if accumulated
  satisfaction would justify two.
- **Letting `transition_t` desync from state.** If you keep the timer when
  changing state, dialogue pools that gate on "minimum seconds in state"
  fire instantly on entry. Reset `satisfaction` (and any local timer) on
  every transition.
- **Calling state machine functions directly from another component.**
  Use `msg.post(".", "force_state", { state = hash("relaxed") })` even
  from a sibling. Direct function calls bypass the state-changed broadcast
  and the aura indicator misses the update.
- **Hardcoding the asymmetry.** If you write `if ladder_kind == hash("monster") then ...`
  in `state_machine.script`, you've broken the data-driven contract. Put
  the asymmetry in `state_ladders.lua` instead.
- **Modifier customer applies its own delta to itself.** Add a check in
  `aura_emitter.script` that excludes its own gameobject from the trigger
  sweep, otherwise the modifier oscillates against itself.
- **Threat dispersal lands in the wrong state.** Default `on_threat` is
  `hash("tense")` for both factions. If you set it to `hash("uncomfortable")`
  to be "less harsh," queue members may stop dispersing and adventurers
  bypass the parry mini-game entirely. Don't soften the threat response
  without redesigning the raid loop.
- **Reading `self.state` from a sibling.** It's not synced. Listen for the
  `state_changed` message instead. The state_machine broadcasts it; siblings
  cache the latest value locally.

## Related skills

- `card-pattern.md` — the visual layer that consumes state changes.
- `conversion-pipeline.md` — the choreography triggered when a customer
  reaches `blissful` AND meets conversion criteria.
- `dialogue-pools.md` (planned) — pool selection conditioned on current state.
- `../defold-platform/defold-scripts-editing/SKILL.md` — `go.property`,
  `msg.post`, lifecycle functions.
