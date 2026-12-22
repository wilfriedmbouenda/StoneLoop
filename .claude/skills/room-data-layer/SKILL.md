---
name: room-data-layer
description: Use when Stoneloop needs to store or read data (tasks, days, day records, settings). Sets up the Room entity, DAO, repository implementation and tests, with migration notes.
---

# Room data layer

1. **Start from the interface** in `:domain` (for example `DayRepository`). It speaks domain models only.
2. **Entity and DAO** in `:app` under `data/local/`. Keep entities separate from domain models,
   with mapping functions both ways.
3. **Repository implementation** in `:app` under `data/`, implementing the `:domain` interface.
   Expose reads as `Flow`.
4. **Tests**:
   - Mapping tests (entity to model and back) as plain unit tests.
   - Repository tests against an in-memory Room database where the build allows it.
5. **Schema changes**: bump the database version and write a migration. Export the schema
   (`room.schemaLocation`) so changes show in review. Never use destructive migration once a
   release is on the Play Store.
6. Register the database, DAOs and repositories in the Koin module.

Room also works in Kotlin Multiplatform, so keep DAOs free of Android-only types to keep win 2 cheap.
