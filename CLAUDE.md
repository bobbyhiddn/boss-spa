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

**Operator hardware:** Linux + Windows dev boxes, **iPhone only** (no Android, no Mac).

This is the worst-case combination for mobile dev: no local iOS toolchain (macOS-only), and no Android fallback for fast iteration. Every mobile build goes through a cloud CI macOS runner. Plan around this aggressively:

**Tier 1 — Desktop preview (95%+ of iteration happens here):**
- Defold editor runs natively on Linux and Windows. **Project → Build → Run** opens the game on the dev machine in seconds.
- **Mouse simulates touch.** Build all touch interactions to be fully testable with mouse input. Don't gate features behind multi-touch or device-specific gestures during prototyping — add those last.
- **Window the game at iPhone aspect ratio** (e.g. 390×844 for iPhone 15) during desktop preview to catch layout issues early.
- This is the only loop measured in seconds. Treat it as the primary surface.

**Tier 2 — iOS Ad Hoc OTA via cloud CI (daily mobile loop):**
- GitHub Actions on `macos-latest` runner builds the `.ipa` with an Ad Hoc provisioning profile (operator's iPhone UDID registered in Apple Developer portal).
- Pipeline uploads `.ipa` + `manifest.plist` to a Tigris bucket with proper Content-Type headers.
- Pipeline posts an `itms-services://?action=download-manifest&url=...` link to Telegram.
- Operator taps link in Safari on iPhone → install in 30 seconds. Cert valid for 1 year.
- **This is the primary mobile loop.** ~5–10 min CI roundtrip per build. NOT optional infra — set up before any meaningful iOS playtest.
- See `.github/workflows/ios-adhoc.yml` and `docs/dev/ios-adhoc-setup.md` (when added).

**Tier 3 — TestFlight (weekly+ release verification only):**
- Existing TestFlight automation handles signed release builds.
- Reserve for things Ad Hoc can't verify cleanly:
  - IAP flow verification (StoreKit needs proper App Store-signed build + TestFlight sandbox account)
  - Push notification testing (APNs production cert path)
  - Native extension validation in release config (`extension-iap`, `extension-firebase`, `extension-admob`, `extension-gpgs`)
  - App Store metadata + privacy manifest validation
  - External playtester distribution (when it's time)

**Why iOS-only is hard, hardcoded reality:**
- iOS Simulator → macOS-only (Xcode component)
- Xcode sideload via USB → macOS-only
- Local codesign of `.ipa` → macOS-only (codesign tool is part of macOS dev tools)
- Defold can produce iOS bundles via its cloud build server from Linux/Windows, but those bundles still need to be signed by macOS-side tooling
- No Android fallback because operator only has iPhone

**Why we set up Ad Hoc + Tigris instead of just TestFlight:**
- TestFlight first build needs Apple review (24–48 hours)
- TestFlight subsequent builds: 5–15 min Apple processing per build
- Ad Hoc + Tigris: 30 seconds from CI completion to install on phone
- TestFlight has tester limits and TestFlight account friction
- Ad Hoc only requires the operator's UDID — no per-test invite flow

**Sideloadly fallback (Windows-only path):**
- If Ad Hoc cert lapses or pipeline breaks: download `.ipa` from Tigris to Windows box, plug iPhone in via USB, drag `.ipa` into Sideloadly, sign with free Apple ID.
- Catch: free Apple ID = 7-day cert expiry, app dies weekly, max 3 free apps.
- Useful as emergency fallback or to test a build for someone without your Apple Developer Program slot.

**Long-term option:** A used Mac mini M1 (~$400–500) unlocks iOS Simulator + Xcode sideload + free local codesign. If iOS becomes the primary monetization target, this is worth budgeting. Until then, the Ad Hoc + Tigris pipeline is the practical answer.

**Never:**
- Don't recommend the Defold Dev App from iOS App Store — Apple pulled it, and even if it were there, the operator has no Mac to pair it with.
- Don't recommend Xcode, iOS Simulator, or any macOS-only tool to this operator.
- Don't recommend Android — operator doesn't have an Android device.
- Don't recommend TestFlight for daily iteration — it's the wrong loop. Reserve for release verification.
- Don't gate gameplay testing on touch-only interactions during prototyping; mouse-on-desktop must work for the inner loop.
- Don't ship a debug-variant build to TestFlight — set release variant before bundling for distribution.
- Don't `git add -A` on builds; Defold output dirs are gitignored but be deliberate.
