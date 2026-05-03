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

**Operator constraint: Linux + Windows only, NO Mac.** This eliminates the entire macOS-dependent iOS toolchain (Xcode, iOS Simulator, local codesign). Plan the workflow around this.

**Daily inner loop = Android-first + desktop preview.**

1. **Desktop preview** — Defold editor runs natively on Linux and Windows. **Project → Build → Run** opens the game on your dev machine in seconds. This is where ~95% of iteration happens: logic, balance, dialogue, card animations, save/load, mini-game prototyping.

2. **Android device with Defold Dev App** — for touch fidelity and "feel" checks:
   - Download the Defold Dev App APK from `defold.com/manuals/dev-app/`
   - Enable USB debugging on the phone (Developer Options)
   - Install via `adb install defold-dev-app.apk` (one time)
   - Phone + dev machine on the same WiFi network
   - In editor: **Project → Build → Target = your phone** (auto-discovers via Bonjour over WiFi)
   - Hot reload pushes script changes in 2–5 seconds
   - This is your daily mobile iteration loop. It's fast.

3. **Or build your own Android dev APK** — `Project → Bundle → Android → Variant: debug` if you want a Boss-Spa-branded dev app instead of the generic one. Same hot-reload behavior.

**iOS is TestFlight-only without a Mac.** This is a hard constraint of the Apple ecosystem.

- You **cannot** run the iOS Simulator (macOS-only).
- You **cannot** sideload via Xcode (macOS-only).
- You **cannot** locally codesign an `.ipa` (codesign tool is macOS-only).
- The Defold editor on Linux/Windows can produce iOS bundles via the cloud build server, but those bundles still need to be **signed** somewhere. Signing requires either a macOS machine or a cloud CI service running on macOS runners.

**Practical iOS path:**
- Use existing TestFlight automation (cloud CI on macOS runners — Codemagic, GitHub Actions with `macos-latest`, Bitrise, Xcode Cloud, or similar) for **all** iOS builds.
- Cadence: weekly TestFlight pass for iOS verification, plus an extra pass before any iOS-specific feature or store-related milestone (IAP, push, privacy manifest).
- Validate everything possible on Android first, where iteration is fast.
- iOS-specific bugs surface on TestFlight builds — accept the slower loop for that platform.

**TestFlight is for verification-only, NOT iteration:**
- IAP flow verification (StoreKit needs signed build + sandbox account)
- Push notification testing (APNs cert path)
- Native extension validation (`extension-iap`, `extension-firebase`, `extension-admob`, `extension-gpgs`)
- App Store metadata + privacy manifest validation
- External playtester distribution
- iOS-specific bug confirmation (input quirks, perf, layout)

**Long-term option to consider:** if iOS becomes the primary monetization target, a used Mac mini M1 (~$400–500) unlocks the iOS Simulator + custom dev-app sideload loop. Until then, ship Android-first and treat iOS as a port that goes through the TestFlight pipeline.

**Never:**
- Don't recommend the Defold Dev App from iOS App Store — it was pulled by Apple, and even if it weren't, the operator can't iterate on iOS without a Mac.
- Don't recommend Xcode, iOS Simulator, or any macOS-only tool to this operator.
- Don't recommend TestFlight for daily iteration — it's the wrong loop, especially at iOS's slow build cadence.
- Don't ship a debug-variant build to TestFlight — set release variant before bundling for distribution.
- Don't `git add -A` on builds; Defold output dirs are gitignored but be deliberate.
