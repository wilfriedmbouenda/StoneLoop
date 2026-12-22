---
name: tdd-feature-loop
description: Use when adding or changing any behaviour in Stoneloop, such as a use case, a rule from docs/PRD.md or a repository. Writes tests on the interface first, runs them red, then implements until green.
---

# TDD feature loop

1. **Find the rule.** Name the PRD IDs this change serves (for example J3, W5). If none fits, stop and ask.
2. **Write the interface first**, in `:domain`: the use case or repository interface, with no body yet.
3. **Write the tests** against that interface, in `:domain/src/test`:
   - One test per behaviour, named after the rule: `` `J3 adding a second big task is blocked`() ``.
   - Cover the edges the PRD names: limits (1/2/3), 15-minute steps, 15 min to 4 h, back to back,
     the sleep window across midnight.
   - Use a fixed `Clock`. Use hand-written fakes for collaborators (in-memory classes that
     implement the `:domain` interface), never a mocking library. Put shared fakes in
     `domain/src/test/.../fakes/` so `:app` tests can reuse the same idea.
   - Flows: test with Turbine.
4. **Run them and see them fail** (`./gradlew :domain:test`). A test that passes before any code exists is wrong.
5. **Implement** the smallest code that makes them pass.
6. **Run all domain tests** again, then report: which rules are covered, what passed, what wasn't run.

Don't edit a test to make it pass unless the PRD changed. If a test seems wrong, say why and ask.
