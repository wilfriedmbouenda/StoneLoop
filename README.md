# Stoneloop

<img src="../../Downloads/stoneloop-repo-files%20(1)/docs/images/stoneloop-hero.png" alt="Stoneloop logo: a 24-hour ring with three green stones" width="240" align="right">

Stoneloop is a native Android day planner for one person. You pick a few tasks for the day, give
each a size, and place them on a 24-hour wheel yourself.

- **Fill the jar:** each morning, add today's tasks as stones. The jar holds 1 big, 2 medium and
  3 small, and a full size stays full.
- **Place them on the loop:** give each task a start time and a length, in 15-minute steps, on a
  24-hour wheel with midnight at the top. Overlaps and your sleep hours are blocked.
- **Live the day:** tick tasks done whenever you like. A red line shows where you are now.
- **Close the day:** a short evening review shows what got done. Each unfinished task is carried
  to tomorrow's jar or dropped. The day ends when the review is finished, not at midnight.

Everything stays on the phone. There is no account and no sync.

Status: in development. Win 1 is this Android app on the Play Store; it isn't released yet.

<br clear="right">

## Screenshots

There are none yet. The app is an empty project until the design system and the first
features land.

## Engineering decisions

Each one is written down before code exists, with its trade-off.

- **Spec first.** [docs/PRD.md](docs/PRD.md) holds every rule with an ID (J1 to J7, W1 to W9,
  S1 to S4, D1 to D4, R1 to R6, P1 to P3, L1 to L2). Open questions were settled one by one
  before any code.
- **Tests first, on interfaces.** A feature starts with tests on its use case or repository
  interface. The implementation comes after, with the tests as the check. Every test name and
  commit message starts with the PRD rule it serves.
- **Android first, Kotlin Multiplatform later.** iOS is planned, but the first goal is one app on
  the Play Store. To keep the later move cheap, the rules live in a pure Kotlin `domain` module,
  and Room and Koin were chosen because both also run in Kotlin Multiplatform.
- **Time is injected.** Use cases never read the system clock. Tests pass a fixed clock, so rules
  like a sleep window that wraps midnight can be tested at any hour.
- **A day is not a date.** A day closes when its review is finished. If the review is skipped,
  the day stays open into the next morning, so no unfinished task disappears unseen.

## Architecture

Two Gradle modules. `app` depends on `domain`, never the other way round.

```mermaid
flowchart TD
    UI["Compose screens"] --> VM["ViewModels (MVI: State, Intents, reducer)"]
    VM --> UC["Use cases"]
    UC --> REPO["Repository interfaces"]
    REPO --> IMPL["Repository implementations"]
    IMPL --> ROOM[("Room")]
    subgraph domain ["domain (pure Kotlin)"]
        UC
        REPO
    end
```

**Stack:** Kotlin, Jetpack Compose, MVI, Room, Koin. Tests use JUnit 4, hand-written fakes and Turbine.
`minSdk` 26. Application id `app.stoneloop`.

## Repository layout

| Path | What it is |
|---|---|
| [`app/`](app) | Android: Compose UI, ViewModels, Room, Koin wiring |
| [`domain/`](domain) | Pure Kotlin: models, rules, use cases, repository interfaces |
| [`../../Downloads/stoneloop-repo-files (1)/docs/PRD.md`](docs/PRD.md) | The product spec, with an ID for every rule |
| [`CLAUDE.md`](CLAUDE.md) | Project rules for Claude Code |
| [`../../Downloads/stoneloop-repo-files (1)/.claude/skills`](../../Downloads/stoneloop-repo-files%20(1)/.claude/skills) | Skills for repeated jobs: `tdd-feature-loop`, `mvi-screen`, `room-data-layer`, `prd-traceability` |

## Building and testing

The project builds with the Gradle wrapper and needs nothing beyond Android Studio.

```bash
./gradlew :domain:test            # domain rules
./gradlew :app:testDebugUnitTest  # app unit tests
./gradlew :app:assembleDebug      # build the app
```

There is no CI yet.

Development is AI-native: Claude Code drafts the spec, the tests and the code under my direction,
and I review and decide every step. The rules it follows are in [CLAUDE.md](CLAUDE.md).

## Roadmap

1. **Win 1:** the Android app on the Play Store, after a closed test.
2. **Win 2:** move to Compose Multiplatform and ship iOS.
3. **Then:** desktop and web. After that, user feedback picks the next feature.

## Trade-offs and future work

- **A later migration.** Starting with Kotlin Multiplatform would avoid moving code later. The
  bet is that shipping one app first is worth it, and the `domain` module keeps the move small.
- **Fakes over a mocking library.** Hand-written fakes take a little more code now, but they move
  to shared Kotlin Multiplatform tests unchanged when iOS arrives.
- **No history screen yet.** Every finished day is saved on the phone, but there's no screen to
  browse past days in the first release.
- **No reminders yet.** A review reminder before bedtime is planned for after the first release.

## License

No license is granted. The source is published for portfolio and review
purposes; all rights are reserved.
