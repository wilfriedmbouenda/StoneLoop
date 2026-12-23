# Stoneloop

A day planner for one person: tasks go in a jar by size, get a time on a 24-hour wheel,
and an evening review carries or drops what's unfinished. The spec is `docs/PRD.md`.
Every rule there has an ID (J1-J7, W1-W9, S1-S4, D1-D4, R1-R6, P1-P3, L1-L2). Read it before any change.

## Where this project is going
- **Win 1 (now):** a plain Android app with Jetpack Compose, released on the Play Store.
- **Win 2 (later):** move to Compose Multiplatform and ship iOS. Keep that move cheap:
  domain code stays in pure Kotlin, and Room and Koin both work in multiplatform code.

## Stack
- Kotlin, Jetpack Compose, single activity. minSdk 26 (Android 8.0).
- Storage: Room. Dependency injection: Koin.
- UI: MVI. One State, Intents and a reducer per screen, in the ViewModel.
- Tests: hand-written fakes, Turbine for flows, kotlinx-coroutines-test for coroutines.
  No mocking library. Fakes implement the `:domain` interfaces and live in test sources.
- `:domain` tests use only KMP-safe test dependencies, from day one: kotlin.test (runner and
  assertions), hand-written fakes, kotlinx-coroutines-test, Turbine. No JUnit 4 imports,
  MockK, Mockito, Truth or Hamcrest in `:domain` (they run on the JVM only).
  `:app` tests may use JUnit 4.
- App id: `app.stoneloop`. Never change it.
- Don't add a library that isn't listed here without asking first.

## Modules
- `:domain` - pure Kotlin (no Android, no Room, no Koin imports). Models, rules, use cases,
  repository interfaces, the `Clock` interface. Most tests live here.
- `:app` - Android. Compose UI, ViewModels, Room entities and DAOs, repository implementations,
  Koin modules, the system `Clock`.
- `:app` depends on `:domain`, never the other way round.

## Time
- Use cases never read the system time. They get a `Clock` from `:domain`; tests pass a fixed one.
- Times of day are minutes since midnight in 15-minute steps (W3). The sleep window can wrap
  midnight (S3), so test both sides of 00:00.
- A day is not a calendar date: it ends when its review is finished (R5, D4).

## How we work (Wilfried's rules)
1. Spec first. If the PRD doesn't cover something, stop and ask. Don't invent behaviour.
2. Tests first, on the interface (repository, use case, maybe ViewModel). Run them and see them fail.
3. Then implement until they pass. Don't change a test to make it pass unless the PRD changed.
4. Every change names the PRD rule it serves, in the test name or the commit message.
5. Small steps: one rule or one use case at a time.

Skills in `.claude/skills/` cover the repeated jobs: `tdd-feature-loop`, `mvi-screen`,
`room-data-layer`, `prd-traceability`.

## Out of scope for win 1 (PRD section 3)
No automatic placement, no dragging arcs, no breaks, no history screen, no editable jar limits,
no notifications or reminders, no sync or accounts, no iOS, desktop or web.
The first one planned after win 1 is a review reminder about 1 hour before the sleep window
(PRD section 3). Don't build it now.

## Why these choices (Wilfried's decisions, Dec 21)
- **MVI over MVVM:** his preference. Intents keep the code cleaner than one function per action.
- **Fakes over a mocking library:** fakes move to shared Kotlin Multiplatform tests at win 2;
  MockK runs on the JVM only. (He first picked MockK, then switched.)
- **KMP-safe test dependencies in `:domain` (Dec 22):** at win 2 the domain tests move to
  shared code unchanged and can run on iOS. Cost: every fake is written by hand.
- **Room and Koin:** both work in Kotlin Multiplatform, so win 2 needs no storage or DI migration.
- **Plain Android first:** one released app is the first win; iOS follows in win 2.
- **Review reminder later:** kept out of win 1 (decided Dec 21).

## Commands
- `./gradlew :domain:test` - domain tests (also runs in Claude Code on the web).
- `./gradlew :app:testDebugUnitTest` - app unit tests.
- `./gradlew :app:assembleDebug` - build the app.

Claude Code on the web can't download the Android SDK, so `:app` builds and UI checks run on
Wilfried's machine. In the cloud, run `:domain` tests and say clearly what wasn't run.
