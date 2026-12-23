# Changelog

All notable public development milestones for Production Core SDK will be documented in this file.

Production Core is currently under active development. Until a formal public versioning strategy is established, current work is recorded under **Unreleased**.

## [Unreleased]

### A0.23B — System Map Architectural Stabilization (2026-12-23)

**Internal technical verification complete.**

#### Changed

- Strengthened separation between logical widget coordinates and visual rendering.
- Clarified renderer and factory responsibilities for canonical widget activation and visibility.
- Reinforced canonical widget ownership, reuse, and recovery.
- Preserved legacy operator infrastructure without destructive cleanup.

#### Fixed

- Unintended widget repositioning during ordinary rendering.
- Incorrect activation of inactive nodes.
- Incorrect selection of legacy widgets as canonical instances.

#### Verified

- Ordinary pointer movement does not trigger registry recovery.
- CORE diagnostics: 155/155.
- System Map regression: 940/940, improved from 918/940.
- Acceptance verification: 26/26.
- Structural runtime integrity: 9/9.
- Combined internal verification: 1,130/1,130 (100%), zero failed assertions and 19/19 CORE diagnostic and System Map regression suites passed.
- Canonical widgets preserved: 11/11; legacy operators preserved: 56/56; canonical identity collisions: 0.

The nine structural comparisons did not independently verify all application-readiness properties or extension object identity. These internal results do not establish production readiness or real-world certification.

See the [A0.23B milestone notes](docs/milestones/a0.23b.md) for the complete verification summary and limitations.

---

### Earlier Unreleased Milestone — Autonomous Application Runtime / Sprint 16.3A

#### Added

- Autonomous Production Core application cold start.
- Application runtime boot state through `AppExtension`, verified as Ready with `booted=True` and `mode=dev`.
- MAIN_UI runtime bootstrap through `MainUIRuntimeBinder`, verified with `bootstrapped=True`.
- Automatic MAIN_UI population on application launch.
- Integrated header, footer, sidebar, and workspace runtime systems.
- Operational workspace page architecture spanning ten primary pages:
  - Dashboard
  - System Map
  - PTZ
  - Media
  - Modules
  - Devices
  - Network
  - OSC
  - Logs
  - Settings
- Active-page visual highlighting in sidebar navigation.
- Canonical navigation/state synchronization.
- System Map runtime integration inside MAIN_UI.
- Runtime System Map node rendering inside the application workspace.
- Runtime System Map node widget rendering with placeholder labels; device-specific metadata and labeling remain future work.
- Navigation support between System Map and other workspace pages.
- Defensive handling for invalid sidebar rows.

#### Changed

- Production Core now transitions from project open into an operational application runtime without requiring manual MAIN_UI population.
- Sidebar navigation now uses a direct mapping between rendered List rows and canonical page IDs.
- Public project documentation now distinguishes operational capabilities from active and upcoming development work.

#### Fixed

##### Sidebar row-coordinate mismatch — Sprint 16.3A

Corrected an off-by-one navigation defect caused by a coordinate-space mismatch between canonical navigation source data and rendered List data.

The canonical `navigation_items` table contains a header row. `select1` removes that header before the data reaches `in1` and the List COMP. As a result, visible List rows are already zero-based.

The previous sidebar callback subtracted the original source-table header offset from the already transformed visible row. This caused page selections to resolve one page early—for example, selecting PTZ could resolve to System Map, while selecting Media could resolve to PTZ.

The mapping contract was corrected so visible List rows now map 1:1 to page IDs.

#### Verified

The corrected navigation contract was verified with the following checks:

```python
cb._ListRowToVisibleRow(..., 2) == 2
sb.GetPageIdForVisibleRow(2) == 'ptz'
cb._ListRowToVisibleRow(..., -1) is None
```

All checks passed.

Operator testing was then completed across all ten sidebar pages, confirming:

- Correct page selection.
- Correct active-page highlighting.
- Correct System Map navigation behavior.
- Stable canonical navigation/state synchronization.
- Defensive invalid-row behavior.

#### Engineering Notes

Sprint 16.3A reinforced a core UI architecture principle for Production Core:

> Canonical source-data coordinates and rendered UI coordinates must have an explicit, testable mapping contract.

The defect was not a failure of page state itself. It resulted from applying a source-data offset after the header had already been removed by the UI data pipeline. Treating each transformation stage as its own coordinate space made the root cause explicit and produced a simpler mapping contract.

---

## Earlier Public Repository Milestones

Before the current runtime milestone update, the public repository established:

- Initial Production Core SDK project overview.
- Documentation asset structure.
- Initial Production Core UI and system architecture visuals.
- README integration for project visuals.

Detailed historical engineering records from earlier internal development stages may be incorporated into future documentation updates.
