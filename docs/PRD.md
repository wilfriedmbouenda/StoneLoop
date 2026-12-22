# Stoneloop: MVP Product Requirements

Status: draft 5, 2026-12-21. Reworked for a plain Android first release (win 1), Wilfried's plan of Dec 21. Scope (section 3) confirmed by Wilfried on Dec 14. Section 8 points settled Dec 15 to 21; review finished Dec 21. App renamed Stoneloop on Dec 15 (formerly Circle Day). Built from Wilfried's interview answers (15 questions, Dec 14).
Each requirement has an ID so we can discuss and test it point by point.

## 1. Product in one paragraph

Stoneloop is a day planner for one person. In the morning you put today's tasks in a jar,
each with a size. Then you give each task a start time and a duration on a 24-hour wheel.
During the day you see your tasks as arcs around the clock and tick them done. In the evening
a short review shows what got done, and you carry or drop the rest. Finishing the review closes
the day and opens tomorrow's jar.

## 2. Who it's for and what success means

- **User:** Wilfried first, every day, on his Android phone.
- **Win 1 (this PRD):** a plain Android app with one feature, the full loop (jar, wheel, day, review),
  built AI-native in a public GitHub repo and released on the Play Store.
- **Win 1 success:** he runs the full loop on his own phone for a week without falling back to
  another tool, and the app is live on the Play Store.
- **Later wins (his plan, Dec 21):** win 2 moves the app to Compose Multiplatform and ships iOS;
  then desktop, then web. After that, user feedback decides the next feature, added to all targets
  at once. Each win stands on its own, so the project can stop after any of them.

## 3. Scope

### In the MVP
1. Jar: add, edit and delete tasks with a name and a size.
2. Wheel: give tasks a start time and a duration, see them as arcs on a 24-hour wheel.
3. Sleep hours shown on the wheel and kept free of tasks.
4. Mark tasks done during the day.
5. Evening review: done and not done, carry or drop each unfinished task, close the day.
6. Saved on the device; each reviewed day is kept as a record.
7. Forest palette, light and dark mode following the phone.
8. Play Store release (see 3.1).

### Not in the MVP (non-goals)
- Automatic placement of tasks (the prototype's scheduler). You place every task yourself.
- Dragging arcs on the wheel.
- Breaks between tasks.
- A history screen for past days (the data is kept, the screen comes later).
- Editable jar limits.
- Notifications and reminders. First candidate for later: a review reminder about 1 hour before the sleep window starts, with its time set in Settings. *(Wilfried's idea, kept for later on Dec 21.)*
- Sync, accounts, backup, sharing.
- Kotlin Multiplatform, iOS, desktop and web (win 2 and after). The domain code stays pure Kotlin so the move is mostly moving files.

### 3.1 Release (win 1)
- The app id is app.stoneloop (decided Dec 21). It never changes after the first upload.
- Store listing: name Stoneloop, short and full description, screenshots, icon (from the design system).
- Data safety form and a privacy policy page. *(Check what Play asks for an app that keeps data only on the device.)*
- Closed test first: a personal developer account opened after November 2023 needs at least 12 testers
  opted in for 14 days before production. *(Confirm the account type.)*

## 4. Concepts

| Concept | Meaning |
|---|---|
| Task | Something to do today: name, size, optional start and duration, done or not. |
| Size | Big, medium or small. |
| Jar | Today's tasks, limited to 1 big, 2 medium and 3 small. |
| Wheel | A 24-hour circle with midnight at the top, showing placed tasks as arcs. |
| Sleep window | The hours you sleep, default 23:00 to 07:00, shown as a shaded arc. |
| Day | One planning cycle. It starts when the previous day's review is finished and ends when its own review is finished, not at midnight. |
| Day record | A saved copy of a reviewed day: its tasks, which were done, and what was carried or dropped. |

## 5. Requirements

### 5.1 Jar
- **J1** You can add a task with a name and a size (big, medium, small).
- **J2** The jar holds at most 1 big, 2 medium and 3 small tasks. The limits are fixed.
- **J3** When a size is full, adding another task of that size is blocked, and the app says which size is full.
- **J4** A task's name can't be empty: blank or spaces-only names are refused. *(Decided Dec 21.)*
- **J5** You can edit a task's name and size at any time. Changing the size respects J2.
- **J6** You can delete a task at any time. Undo is offered for about 5 seconds right after, then the delete is final. *(Decided Dec 21.)*
- **J7** Tasks carried from yesterday's review appear in the new jar and count toward J2.
  They can never break the limits, since they come from a jar that already respected them,
  but they can leave fewer free slots.

### 5.2 Wheel and placement
- **W1** The wheel is a 24-hour circle with midnight at the top.
- **W2** Below the wheel, a list shows every task in the jar, placed or not.
- **W3** Tapping a task in the list lets you pick a start time and a duration, both in 15-minute steps.
- **W4** A placed task shows as an arc on the wheel from its start to its end.
- **W5** Placing or moving a task so that it overlaps another placed task is blocked.
- **W6** Two tasks may sit back to back (one ends at 10:00, the next starts at 10:00). No break is required.
- **W7** You can change a task's time or clear it, which takes it off the wheel and keeps it in the list.
- **W8** A red line shows the current time on the wheel. *(Decided Dec 21; exact color set in the design system.)*
- **W9** A task lasts at least 15 minutes and at most 4 hours. *(Decided Dec 15.)*

### 5.3 Sleep window
- **S1** The sleep window shows as a shaded arc on the wheel. Default 23:00 to 07:00.
- **S2** You can edit the sleep window's start and end, in 15-minute steps.
- **S3** No task can be placed so that any part of it falls inside the sleep window.
- **S4** If a change to the sleep window would cover a placed task, the change is blocked until you move or clear that task. *(Decided Dec 15.)*

### 5.4 During the day
- **D1** You can begin the day with some tasks still unplaced. They stay in the list and can be placed later.
- **D2** You can mark a task done, or undo that, at any time with a tap.
- **D3** There are no locked phases: the jar and the wheel stay editable all day.
- **D4** If you don't finish the review, the day stays open into the next morning. You see that day's wheel until you finish its review, then the new day's jar opens. *(Decided Dec 21.)*

### 5.5 Evening review
- **R1** You can open the review at any time.
- **R2** The review lists every task as done or not done. An unplaced task counts as not done unless you marked it done (D2).
- **R3** You can correct done or not done in the review.
- **R4** For each unfinished task you choose carry or drop. Carry moves it to tomorrow's jar with its name and size, and its time cleared.
- **R5** Finishing the review saves a day record (P2) and opens a new day whose jar holds only the carried tasks.
- **R6** The review can't be finished until every unfinished task has carry or drop chosen: Finish stays off until then. *(Decided Dec 21.)*

### 5.6 Persistence
- **P1** Everything is saved on the device, so closing or restarting the app loses nothing.
- **P2** Each finished review is stored as a day record. There's no screen for records in the MVP.
- **P3** The sleep window setting is saved.

### 5.7 Look
- **L1** The app uses the Forest palette from the HTML prototype. Exact values are set on the design system page.
- **L2** Light and dark mode follow the phone's setting.

## 6. Domain rules to test first (TDD targets)

These are the rules the tests on interfaces should pin down before any UI:
1. Jar limits and names: add and resize respect 1/2/3, blank names refused (J2 to J5, J7).
2. Placement: 15-minute steps, 15 min to 4 h, overlap blocked, back to back allowed (W3, W5, W6, W9).
3. Sleep window: placement blocked inside it, including a window that wraps midnight, and a window change that would cover a task is blocked (S3, S4).
4. Done and undone (D2, R3).
5. Review: carry and drop, Finish blocked until every unfinished task has a choice, new day with carried tasks only, day record saved (R4 to R6).
6. Delete with undo for about 5 seconds, then final (J6).

Candidate use cases: AddTask, EditTask, DeleteTask, UndoDelete, PlaceTask, ClearTaskTime,
SetTaskDone, SetSleepWindow, FinishReview. Candidate repositories: DayRepository (current day and
its tasks), DayRecordRepository, SettingsRepository.

## 7. Screens (first idea, to settle with the design system)

1. **Jar**: today's tasks grouped by size, slots showing what's left, add button.
2. **Wheel**: the 24-hour wheel, the task list below it, a Review button.
3. **Review**: done and not done, carry or drop on each unfinished task, Finish button.
4. **Settings**: sleep window.

## 8. Open questions for our pass

1. ~~Carried tasks over the limit~~ Settled: can't happen, see J7.
2. ~~Sleep window change with tasks inside it~~ Decided Dec 15: blocked, see S4.
3. ~~Duration limits~~ Decided Dec 15: 15 minutes to 4 hours, see W9.
4. ~~Now-line~~ Decided Dec 21: keep the red line, see W8.
5. ~~Undo window~~ Decided Dec 21: about 5 seconds, see J6.
6. ~~Blank names~~ Decided Dec 21: refused, see J4.
7. ~~Finishing the review early~~ Decided Dec 21: Finish waits, see R6.
8. ~~Review reminder~~ Decided Dec 21: later, see section 3 non-goals.
9. ~~Skipped review~~ Decided Dec 21: the day stays open, see D4.

All points settled. PRD review finished Dec 21.

## 9. Technical constraints (settled in the CLAUDE.md step)

- Plain Android app with Jetpack Compose for win 1 (decided Dec 21). Kotlin Multiplatform comes in win 2.
- Domain code (models, rules, use cases, repository interfaces) in its own pure Kotlin `:domain` module, which the `:app` module depends on (decided Dec 21).
- Storage: Room, which also runs in Kotlin Multiplatform, so win 2 needs no storage migration (decided Dec 21).
- Dependency injection: Koin, which works in both the Android app and the later multiplatform one (decided Dec 21).
- Also decided Dec 21: minSdk 26, MVI, JUnit 4 with hand-written fakes and Turbine (fakes replaced MockK on Dec 21), an injected clock, app id app.stoneloop. The full list is in CLAUDE.md.
- Test-first: tests on repository and use case interfaces, maybe ViewModels, before implementation.
- Built with Claude Code on the web. Note: its default network can't download the Android SDK,
  so Android builds and UI checks run on Wilfried's machine; shared logic tests run in the cloud.
