# Changelog

## Table of Contents

- [0.4.0 — 2026-12-30](#040--2026-12-30)
- [0.3.0 — 2026-12-29](#030--2026-12-29)
- [0.2.0 — 2026-11-27](#020--2026-11-27)
- [0.1.0 — 2026-11-26](#010--2026-11-26)

---

## [0.4.0] — 2026-12-30

- Updated `@commonkads/engine` to `^0.11.0` — the engine now rejects malformed Assessment and Diagnosis verdicts instead of treating them as a pass, enforces task `outputSchema`, validates `catalog.yml`/`knowledge-model.yml`, and fails duplicate task names (see the engine changelog for the full list)
- Test fixture: the fake inference provider now returns a valid `evaluate` verdict (`[{name, result: 'Pass'}]`) instead of `[]`, since the engine rejects empty or malformed assessment verdicts rather than treating them as a pass

---

## [0.3.0] — 2026-12-29

- Updated `@commonkads/engine` to `^0.7.0` — engine now enforces declared `outputRoles` and routes `dynamicInputRoles` into prompts
- Includes the engine 0.5.0 knowledge-model migration and the 0.6.0 renames, which were not released separately

---

## [0.2.0] — 2026-11-27

- Updated `@commonkads/engine` to `^0.4.0`
- Renamed `IFileStore` → `IStorageBackend`, `IInferenceProvider` → `InferenceProvider` throughout
- Replaced `FileStoreKnowledgeAdapter` with an inline `ICatalog` shim; `RuntimeEngine` now takes only the inference provider

[Full change log →](docs/specs/features/update-engine/07-changes.md)

---

## [0.1.0] — 2026-11-26

- Initial REST API with `/health`, `/ready`, `/domains`, and `/execute` endpoints
- Multi-stage Docker build with optional provider installs (`aws`, `anthropic`, `google`)
- Full PSM task execution via `@commonkads/engine`

[Full change log →](docs/specs/features/initial-version/07-changes.md)
