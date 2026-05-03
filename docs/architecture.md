# Architecture

The four-layer pattern. See the strategy doc (Legate note
`library.concept.boss-spa-agentic-development-strategy`) for the long-form
reasoning. This file is the in-repo summary.

## Layers

1. **Primitives** — `main/entities/*.go`. Bare game-object templates. Transform
   plus a coordinator script plus a list of attached components. No logic.
2. **Components** — `main/components/*.script` and `main/components/lib/*.lua`.
   Single-concern Lua scripts. Talk to siblings only via `msg.post`.
3. **Systems** — `main/systems/*.lua`. Module-level singletons. Hold global
   state. Loaded once at boot.
4. **Skills** — `.claude/skills/`. Markdown files teaching the agent how to
   extend the three layers above without rediscovering the architecture.

## Initial primitive set

`customer.go`, `staff_card.go`, `station.go`, `floor.go`, `golem.go`,
`queue_slot.go`, `speech_bubble.go`, `minigame_root.go`, `boss_marker.go`,
`chair.go`.

## Initial component inventory

`state_machine`, `bouncer`, `service_provider`, `service_consumer`, `dialogue`,
`relationship`, `queue_member`, `conversion_animator`, `aura_indicator`,
`card_frame`, `parry_target`.

## Initial system inventory

`economy`, `peace_meter`, `raid_director`, `floor_director`, `save_system`,
`avatar_atlas`, `audio_director`, `dialogue_director`, `analytics`.

## Why this shape

Defold's runtime fights archetypal/data-oriented ECS. What we get instead is
OOP-with-discipline: entities are bags of components, components are reusable
behavior modules, systems coordinate cross-entity state, and message passing
keeps couplings explicit.
