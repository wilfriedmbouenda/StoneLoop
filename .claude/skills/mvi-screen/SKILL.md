---
name: mvi-screen
description: Use when creating or changing a Stoneloop screen (Jar, Wheel, Review, Settings). Sets up the MVI State, Intents, reducer, ViewModel and Composable with previews.
---

# MVI screen

For a screen named `X`, in `:app` under `ui/x/`:

1. **`XState`**: one immutable data class with everything the screen draws. No Android types.
2. **`XIntent`**: a sealed interface, one entry per user action (for example `AddTask`, `PlaceTask`).
3. **Reducer**: a pure function `(XState, result) -> XState` where it can be pure, so it's testable without Android.
4. **`XViewModel`**: exposes `state: StateFlow<XState>` and one `onIntent(intent: XIntent)`.
   It calls `:domain` use cases. It holds no business rules; those live in `:domain`.
   One-off effects (like the 5-second undo, J6) go through a separate `Flow`, not the state.
5. **`XScreen` Composable**: takes `state` and `onIntent`, nothing else. Stateless, so it previews.
6. **Previews**: light and dark (L2), plus an empty state and a full jar.
7. **Tests first** (use `tdd-feature-loop`): ViewModel tests with Turbine on `state`, a fixed `Clock`, fakes for repositories.
8. Register the ViewModel in the Koin module.

Use design system tokens (colors, spacing, type) once the design system exists. Don't hard-code colors.
