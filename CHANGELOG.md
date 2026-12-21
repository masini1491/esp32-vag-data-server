# Changelog

## [Unreleased]

### Software / Host capabilities

- Added the host-testable Classic CAN ISO-TP / `DiagnosticTransport` core (Phase 2A), followed by guarded Generic OBD-II PID/VIN reads and the bounded Mode `0x03` raw stored-DTC slice (Phases 3A–3C).
- Added guarded Generic UDS `0x22` ReadDataByIdentifier and bounded `0x19/0x02` raw DTC/status host slices (Phases 4A–4C); unsupported services and arbitrary diagnostic TX remain outside the implemented allowlist.
- Added normalized VehicleData sample semantics, bounded Store/Cache, cooperative Scheduler core, profile identity/capability boundaries and read-only application snapshot projection (Phases 5A–6b and application read model).
- Added host-side BLE logical payload/mock, Web API/UI fixture path, and bounded Logger/export record/decoder. These do not establish real BLE/GATT/radio, live ESP32 Web/Wi-Fi, persistence or physical behavior.

### CI

- Expanded GitHub Actions Host Tests from the historical Phase 2A C++-only evidence to C++ host compile/regressions plus Node.js Web fixture tests on Ubuntu; Node is pinned to `24.19.0`.

### Correctness fixes

- VAG-CORR-001 hardened bounded diagnostic response overflow/recovery, OBD request preservation, cross-block STmin scheduling and CAN frame validity. Its tested evidence remains tied to its recorded local host-test SHA.
- VAG-UTF8-001 rejects malformed UTF-8 at shared bounded-text/model ingress while preserving valid UTF-8 bytes and existing Web/BLE/export wire schemas. Its implementation and original local host evidence remain tied to their recorded commit; later CI evidence is tracked separately.

### Architecture / research / documentation

- Established Architecture Freeze v0.1–v0.4 and Generic Core, DiagnosticTransport, Brand Layer, profile, capability, read-only and transport-extension boundaries.
- Added hardware abstraction and ESP32-S3 Classic CAN/TWAI foundation, deterministic CAN/clock host testing, upstream reference research and portability research records.
- Added the Kamiq primary research/validation target and future Kamiq → T-Roc → RAV4 → Wish portability sequence. No vehicle support or physical validation is implied.

### Earlier architecture / research history

- Initial repository structure and Architecture Freeze v0.1.
- Read-only diagnostic and hardware abstraction policies; upstream reference catalog, initial research backlog and detailed upstream research notes.
- Added Kamiq 2024 vehicle coverage findings, reference evidence classification and host-side protocol testing guidance.
- Architecture Freeze v0.2; added brand-independent Generic Core and DiagnosticTransport / Brand Layer boundaries.
- Added future portability validation plan for Kamiq → T-Roc → RAV4 → Wish.
- Architecture Freeze v0.3; added Brand Extension / Brand Profile Set / Active Profile boundaries, capability-driven VehicleData architecture and Deep Diagnostic / SRS on-demand responsibility model; clarified firmware builds need not include all brands.
- Added host-testable generic CAN frame, Board Profile, HardwareConfig and CAN HAL foundation; deterministic Mock CAN, Fake Clock and targeted host tests; ESP32-S3 Classic CAN / TWAI backend with Arduino integration boundary.
- Consolidated Phase 1 foundation audit and implementation gate; added the initial minimal GitHub Actions host-test CI and expanded deterministic Phase 1 CAN tests.
- Reorganized upstream reference evidence and added future K-Line / motorcycle portability research, local T-Roc / RAV4 / Wish summaries and the Kamiq primary validation-target summary.
- Architecture Freeze v0.4; clarified diagnostic-link / transport extensibility without adding motorcycle support.
