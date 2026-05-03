# CLAUDE.md

## Current focus: Floor 1 vertical slice

The first milestone is a runnable vertical slice of Floor 1 — the smallest thing that proves the architecture works end-to-end.

Scope:

- **Suds** — the front-of-house staff card (first character to mirror for all future staff cards)
- **Queue** — customers walk in, line up, advance through a service slot, leave satisfied
- **Two customer types** — one monster (e.g. goblin) using the **Tense → Uncomfortable → Relaxed → Blissful** ladder, one adventurer (e.g. squire) using the **Tense → Confused → Relaxed → Blissful** ladder. The asymmetry on the middle state is deliberate; see `state-machine.md`.
- **Two stations** — one staffed by Suds, one second station to prove `service_provider.script` is reusable across station types
- **Save/load** — JSON via `cjson` for now. Persists currency, queue state, per-customer relationship multipliers. See `save-schema.md` (not yet written — first save touch needs to author it).

What's deliberately **out of scope** for the slice: floor unlocks, raid director, mini-games beyond a single placeholder, IAP, ads, analytics. Don't pre-build those — the skills will be written when their slice lands.

## How to start a session

1. Read `AGENTS.md` (one minute, stable).
2. Read this file (`CLAUDE.md`) for current focus.
3. Read whichever skills the task names. Skills live in `.claude/skills/boss-spa/` (game-specific) and `.claude/skills/defold-platform/` (engine-specific).
4. Mirror existing files. Don't reinvent. If a pattern doesn't exist yet, the skill should tell you to create it.
5. Commit small. One concept per commit.

## Skills authored so far

- `card-pattern.md` — adding a new staff card (StaffCard frame, portrait slot, name plate, registration)
- `state-machine.md` — the four-state ladder, monster vs adventurer asymmetry, state-modifier customer types
- `conversion-pipeline.md` — raid-form → staff-form transformation choreography

The rest are stubs to be written as their feature lands. See the strategy doc for the full inventory.

## Skills NOT yet authored (write before touching the relevant feature)

- `floor-progression.md`, `avatar-atlas.md`, `save-schema.md`, `minigame-framework.md`, `dialogue-pools.md`, `relationship-tiers.md`

## Files to mirror

When in doubt, mirror these reference files:

- Primitive: `main/entities/customer.go`
- Component: `main/components/state_machine.script`

## Open questions (don't block the slice, but capture answers when you encounter them)

- Save format: JSON (`cjson`) vs binary serializer (`bitser`-style). Currently leaning JSON for the slice, revisit before save-schema lock.
- Avatar atlas budget: how many avatars on screen simultaneously?
- Tween library: roll our own vs `defold-tweener`?

## Don't

- Don't port LÖVE-style imperative code. Defold uses message passing — components don't call each other directly.
- Don't add cross-component coupling. If two components need to talk, they do it via `msg.post()`.
- Don't put gameplay logic in primitives (`.go` files). Those are bare-bones templates. Logic lives in `.script` components.
- Don't `git add -A`. Add specific files. The repo is small and the agent should know exactly what changed.

## Dev workflow / playtesting

The Defold Dev App is **no longer on the iOS App Store** (Apple pulled developer/sandbox utility apps under their guideline tightening). Don't suggest it. The current path is:

**Daily inner loop (fastest):**
- **Desktop preview** — Defold editor's "Build → Run (HTML5/Native)" on Mac. Sub-second iteration. Use this for logic, balance, dialogue iteration. ~95% of work happens here.
- **iOS Simulator** — Bundle for iOS Simulator (no signing required) when you need to verify touch input, layout on device dimensions, or platform-specific code paths. Faster than physical device for daily UI work.

**Weekly device pass (feel checks):**
- **Custom dev app build** — Project → Bundle → iOS Application → enable dev variant / hot reload. Produces a `.ipa` of *Boss Spa* preconfigured as a dev app.
- Sideload via Xcode → Window → Devices and Simulators → drag `.ipa` to device.
- Sign with free Apple ID (7-day cert, reinstall weekly) or paid Developer ($99/yr, 1-year cert).
- Once installed, editor pushes script-level hot reload over WiFi.

**Weekly+ release pass (verification only):**
- **TestFlight** — for things that need a real signed release build:
  - IAP flow verification (StoreKit needs signed build + sandbox account)
  - Push notification testing (APNs cert path)
  - Native extension validation (`extension-iap`, `extension-firebase`, `extension-admob`, `extension-gpgs`)
  - App Store metadata + privacy manifest validation
  - External playtester distribution
- Existing TestFlight automation handles the upload pipeline.

**Android equivalent:**
- Defold Dev App APK is at defold.com/manuals/dev-app — sideload via `adb install` with USB debugging enabled. Or build your own via Bundle → Android → dev variant.

**Never:**
- Don't recommend the Defold Dev App from iOS App Store. It's not there.
- Don't use TestFlight for daily iteration — too slow, wastes your existing automation budget on the wrong loop.
- Don't ship a debug-variant build to TestFlight — make sure release variant is set before bundling for distribution.
