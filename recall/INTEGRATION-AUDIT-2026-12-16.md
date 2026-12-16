# Romy integration audit — 2026-12-16

**Purpose:** establish a source-backed baseline for bringing the existing Romy components into one usable application. This is an implementation inventory, not a redesign or an authorization to change agreed architecture.

**Inspection method:** read-only inspection of GitHub source, API contract, project governance, Manager documentation, and the user's local repository/runtime inspection supplied on 2026-12-16. No local build or hardware operation was performed during this audit.

## 1. Repository baseline

| Repository | Inspected ref | Baseline / observation |
|---|---|---|
| `romy-prime/romy` | `main` | `e18aade8a8ad10fc4f4306f00a0b868d6b19ff69`; matches the local `/home/h3x/src/romy` HEAD reported by the inspection. |
| `romy-prime/romycore` | `main` | `3f1d229a1c1cf01e50a5efe88adbccfe03ae4e36`; matches the local checkout reported by the inspection. |
| `romy-prime/romy-docs` | `main` | `11555c707a97bedba2468742fe7dfa7902b28d18`; matches the local checkout reported by the inspection. |
| `romy-prime/-romy-workbench` | `feature/connector-api-foundation` | `e18aade8a8ad10fc4f4306f00a0b868d6b19ff69`. The local workbench checkout was reported at `0e5fbc861911073049283ed3eeb1376a3b3be4b9`: remote branch is 35 commits ahead, 0 behind. The remote workbench feature ref and `romy/main` resolve to the same commit SHA. |
| `romycore-dub-studio` | local standalone checkpoint | Not a Git repository. Preserve it as a separate checkpoint; do not overwrite or discard it. |

The local inspection reported clean worktrees for the four Git repositories. This records the state observed then; it does not prove that the local working copies remain unchanged now.

## 2. What is already in the application source

### RomyCore native Manager

The Qt 6 Manager is already part of `romy` under `manager/`. Its current source includes:

- Overview / Home
- Pipelines and compatibility matrix
- Model catalogue and model jobs
- Capability assignments
- Imports and ownership
- Memory and Knowledge
- Runtime registrations and lifecycle
- Guided setup and first-run installer wizards

The Manager uses the Go Core API client; it is not intended to duplicate Core business logic. CMake currently defines two optional Qt test executables: Core API client tests and model-inventory tests. A successful source read is not evidence that the current local build or all Manager screens have been validated on ZN2.

### Coding workspace

The coding workspace is already present in source:

- `internal/app/coder.go` — workspace and coding orchestration, including Architect Mode.
- `internal/httpapi/coder.go` — versioned HTTP handlers.
- `internal/coder/workspace.go` — workspace operations.
- `cmd/romy-code-agent/main.go` — user-space bridge, default loopback address `127.0.0.1:8097`.
- `web/src/coder.js` — Romy-Face coding workspace.
- `extensions/romy-vscode/` — VS Code integration on the matching workbench feature snapshot.
- `internal/app/coder_architect_test.go` — Architect Mode tests.

**Correction to the earlier status interpretation:** `agent_mode: direct` in the live coder status is not, by itself, evidence that Architect Mode is disabled. It describes the current direct/write transport mode. Architect Mode is implemented in source and has tests.

### Live dubbing

The application source contains `cmd/romy-live-dub/main.go`, with both interactive CLI mode and a loopback PipeWire bridge mode. This is evidence that the live-dubbing bridge exists in `romy`; it is **not** proof that it is equivalent to the separate `romycore-dub-studio` checkpoint or that the complete studio workflow has been integrated into Romy-Face. Those must be compared before consolidation.

### Know, Think, Learn and Speak

The product architecture names these as distinct components, but they do not all exist as separate deployable services in the inspected source:

- **Think / Learn:** the current Go source contains `internal/memory`; `internal/memory/learn.go` implements queued session curation with confidence/review gates. Its comments describe the model-proposed Context Manager work as `romy-think` and the deterministic policy gate as `romy-learn`. This is implementation inside Romy's Core, not proof of separately installable Think/Learn services.
- **Speak:** speech functionality is present in `internal/speech`, and `cmd/romy-live-dub` supplies the live PipeWire bridge. The standalone dubbing studio checkpoint remains a separate comparison item.
- **Know:** the agreed Knowledge Library architecture defines an independent application/service with its own data, ingestion, indexes, API, CLI, admin UI and backups. The inspected `romy` source contains Core intake/memory code, but no independent Knowledge Library service, CLI or administration application. No separate Romy-Know repository appeared in the inspected `romy-prime` organization repositories. The Library therefore remains a documented product component and integration requirement, not a completed independent service.

Do not treat Core's current `internal/intake` or `internal/memory` packages as substitutes for the independently owned Knowledge Library. Romy is intended to consume the Library through its versioned API.

### Installer and provisioning

The source includes `cmd/romy-provision` and a native Installer Wizard. The provisioning CLI exposes inspect, validate and explicitly approved apply operations. The packaged systemd source includes the main `romy.service`, sysusers and tmpfiles definitions. The installer architecture specifies partition-only selection, the `romycore:romycore` identity, `/etc/romycore.conf` and `/etc/romycore.d/`, storage tiers and post-install verification.

The Gentoo ebuild builds and installs both `/usr/bin/romy-code-agent` and `/usr/bin/romy-live-dub`. Its systemd install section, however, installs only `romy.service` plus sysusers/tmpfiles definitions; the inspected `packaging/systemd/` tree has no dedicated code-agent or live-dub unit. The systemd installation guide documents only the Core service. This establishes a packaging/startup question, not proof that a dedicated unit is required: the intended user-session launch design must be checked before changing it.

The provisioning source already enforces the owner's partition-only rule: whole physical disks are marked unselectable; only partition/LVM/crypt device types are considered; active swap, protected OS mounts and undersized partitions are rejected. The validation path rejects an unformatted partition unless `format_approved` is explicitly true, previews generated mount units and config snippets, and has tests for whole-drive rejection, OS/swap rejection, single-SSD defaults and multi-tier storage layouts. Existing mounted partitions are preserved when already mounted at their requested target. These are source-level checks and tests, not a fresh test run or a validation of ZN2's actual devices.

The design and code presence still require target-machine validation. In particular, no filesystem or service changes should be attempted merely as part of this audit.

## 3. Live runtime evidence from ZN2

The Core health endpoint returned `ok: true`. The coder status returned:

- `workspace_root: ""`
- `writable: false`
- `bridge_url: http://127.0.0.1:8097`
- `bridge_online: false`
- `agent_mode: "direct"`
- no pending approvals

The model-pool endpoint reported three pools and candidate models. The returned pool entries marked execution targets `unverified`; labels such as CPU or CUDA must not be treated as proof of a successful inference on that device.

**Practical conclusion:** the confirmed immediate blocker is that no workspace directory is selected. The source's `Status()` implementation sets `agent_mode` to `direct` when the bridge health check is unavailable; in that mode it tests whether the Core process itself can create a temporary file inside the selected workspace. It reports `user-bridge` and writable when the optional bridge is online. Because `workspace_root` is empty, direct writability is false regardless of filesystem permissions. The offline bridge is a separate fact: it matters if the system-mode Core cannot access a user-owned workspace and needs the user-session bridge, but it is not proof that all workspace writes require that bridge and is not evidence that Architect Mode is disabled.

The Gentoo ebuild builds and installs `/usr/bin/romy-code-agent`, but its systemd install section packages only `romy.service` and the Core sysusers/tmpfiles definitions. The inspected `packaging/systemd/` tree has no dedicated `romy-code-agent.service`, and the systemd installation guide documents only the Core service. The intended user-session startup mechanism therefore remains undocumented in the inspected material. Do not assume a new systemd unit is the correct fix until that design is checked.

## 4. Manager/API coverage and confirmed gaps

The API map and Manager source show that Overview, backend registration, model inventory/catalogue, approved model lifecycle, storage settings/diagnostics, capability assignments and provider runtime administration already have corresponding Core operations and Manager UI.

The following remain genuine integration/API gaps in the inspected contract:

1. **Independent Knowledge Library storage settings.** The Library owns its collections, sources, indexes and ingestion workspace. Its active data root must be managed through the Library service; the current Core API does not expose that setting to Manager.
2. **Python runtime / virtual-environment root.** This belongs to Runtime Manager, not model storage. A general Python environment-root manager/API is not present in the inspected Core contract.
3. **Core-owned repeatable diagnostics.** There is no first-class test registry, test-run operation and persisted structured test report.
4. **Core-owned structured log access.** Core writes structured logs to stdout, but the API has no log-query surface with filtering, pagination/streaming and redaction.
5. **General backup/export/restore.** There is no general snapshot/manifest/export/import/integrity/restore-test API. The source-preserving Ollama store migration utility is not a general backup system.
6. **Manage-only local resource discovery/import.** The current API slice records external registrations as passive metadata; the discovery and authorized import workflow is not implemented here.

The existing API map is explicit that new Manager operations must first be implemented in Go Core, described in `api/openapi.yaml`, and covered by Core tests. Manager must not invent GUI-only substitutes.

## 5. Immediate operational blockers and verification boundaries

| Item | Evidence | What is needed |
|---|---|---|
| Workspace root | Empty in live coder status | Configure a user-approved project workspace through the existing Core contract; verify path and write permissions. |
| Code-agent bridge | Offline at loopback port 8097 | Identify the intended startup mechanism and inspect its logs/status; then verify bridge health and workspace-scoped writes. |
| Architect Mode | Implemented in source and tests | Exercise it end-to-end after the workspace and bridge work. |
| Compute pool targets | Reported as unverified | Run a controlled, non-destructive inference test per owned backend and record actual device execution evidence. |
| Manager | Source and API-backed screens exist | Build and run the current Manager on ZN2; test each implemented screen against the running Core. |
| Dubbing | Bridge source exists; separate checkpoint is outside Git | Compare the standalone checkpoint with the in-repo implementation before deciding what is missing. |

## 6. Safe integration order

1. **Restore the existing coding workspace operational path**: determine intended bridge startup, configure the workspace root, verify health and scoped write/command behavior, then exercise Architect Mode in Romy-Face and VS Code.
2. **Validate the existing Manager** against the live Core on ZN2. Do not reimplement screens that already work.
3. **Reconcile the standalone dubbing checkpoint** with `cmd/romy-live-dub` and the existing speech/media API before moving or replacing anything.
4. **Implement only the already documented Core/API gaps**: Knowledge Library storage settings, Python runtime root, Core-owned diagnostics, structured logs, and backup/restore—each with OpenAPI updates and Core tests before Manager UI depends on it.
5. **Reconcile packaging** with the verified runtime design, including how the user-space code agent and live-dubbing bridge are installed and started. Do not add systemd units by assumption.
6. **Update the project status records** only after each item has been tested on the target environment.

## 7. Safety and scope

- No repository was reset, merged, force-pushed or overwritten during this audit.
- No local files, services, mounts, partitions, models or databases were changed.
- The separate dubbing checkpoint remains protected.
- No claim of current build success or target-machine validation is made here.
- Continue to follow `romy/docs/project-governance.md`: inspect before changing, use an isolated phase worktree for code changes, preserve the protected source tree, and do not change agreed architecture without the owner's explicit approval.

## Sources inspected

- `romy` `main` at `e18aade8a8ad10fc4f4306f00a0b868d6b19ff69`: project governance, architecture/build status, Manager source, Core API contract, coder/Architect source and tests, live-dub source, provisioning source and systemd package files.
- `romy` `docs/manager-api-map.md` and Manager documentation at the same source baseline.
- `romycore` `main` at `3f1d229a1c1cf01e50a5efe88adbccfe03ae4e36`.
- `romy-docs` `main` at `11555c707a97bedba2468742fe7dfa7902b28d18`.
- `-romy-workbench` `feature/connector-api-foundation` at `e18aade8a8ad10fc4f4306f00a0b868d6b19ff69`.
- User-provided local repository inspection and live Core API output from 2026-12-16.


## 7. Romy-Manager functional review

The Manager source was reviewed beyond its page inventory, including the Qt navigation, page-to-Core calls, import/ownership behavior, runtime page, installer entry point, CMake targets, tests and CI workflow.

### Current Manager structure

- Seven top-level navigation entries: Home & Coach; What Romy Can Do; Models & Tools; Memory & Knowledge; Imports & Ownership; Storage; Advanced.
- Advanced contains five tabs: System Overview, Backends & Discovery, Models & Jobs, Assignments, and Runtimes.
- Expert Mode defaults to off for a new UI settings profile. It hides the last three top-level entries (Imports & Ownership, Storage and Advanced); the Setup Wizard remains separately accessible. This is a deliberate visibility choice in the current source, but should be considered when validating the first-run and normal-user experience.
- The active first-run entry point is `InstallerWizardDialog`, which invokes the separate `romy-provision` executable. `SetupWizardDialog` is still compiled by CMake but is not referenced by `MainWindow` in the inspected source. Treat it as a possible legacy duplicate, not as safe-to-delete until all repository references and intended behavior are checked.

### What the existing pages actually do

- **Home / Coach and Pipelines:** present the overview and pipeline/capability views using Core-backed data.
- **Models & Tools / Advanced Models & Jobs:** catalogue, installed inventory, model lifecycle jobs and assignments use Core APIs. Destructive model actions remain confirmation/approval gated.
- **Backends & Discovery:** backend registration and management are Core-backed. The passive observation action calls `GET /api/v1/connectors/discover`; candidates can be declined or restored. Non-owned resources remain observation-only.
- **Imports & Ownership:** the page supports explicit local model-file import (preview, copy into a Romy-managed store, SHA-256/format verification, retain original) and a separate, re-verified original-file removal action. It also displays ownership records, verifies ownership and attests managed runtimes. It is not yet a general import UI for discovered applications, services or arbitrary local utilities.
- **Memory & Knowledge:** this is a real Core-backed page for Core memory records, curation queue/lifecycle and the existing Core topic-knowledge collections/documents/ingestion/search endpoints. Those routes are implemented in `internal/httpapi/server.go` and `internal/httpapi/memory.go`. This does not make the separately specified Romy-Know / independent Knowledge Library service complete.
- **Storage:** application locations and model storage are editable through Core, with diagnostics and provider-store discovery. The Knowledge Library tab is explicitly informational: its text says the independent Library service and storage-settings API are not connected and does not write the legacy Core migration field.
- **Runtimes:** the current page manages Core provider runtime registrations and their supported lifecycle. It is not a general Python virtual-environment manager and does not configure the independent Python runtime root.

### Important boundary: Manager is not currently the coding IDE or package workbench

The Core has a substantial coder API and Romy-Face has `web/src/coder.js`, but the inspected Qt Manager does not instantiate a coding-workspace page or call the `/coder/*` endpoints. This is not a reason to duplicate the browser coding workspace in Qt. The Manager's missing role is system-side configuration and operational control for that workflow: workspace/runtime configuration, verified diagnostics, build/test environment administration and packaging-target status.

No Gentoo ebuild author/build/QA workflow, Arch PKGBUILD/makepkg workflow, SteamOS compatibility workflow, or cross-distribution packaging adapter is exposed by the Manager source reviewed. The Gentoo ebuild builds and installs the Manager when `gui` is enabled, but that is packaging Romy itself, not a packaging-engineering capability inside Romy.

### API contract drift — high priority

A source-level comparison of `internal/httpapi/server.go` route registrations against `api/openapi.yaml` found:

- 209 registered HTTP handlers in the Go server, including the static `GET /` UI handler.
- 76 documented OpenAPI operations.
- 132 API handlers are registered but absent from the OpenAPI contract (the additional unmatched handler is the static UI route).

The omissions include the complete coder API family, Core memory and topic-knowledge endpoints used by the Manager, speech, restore, video-generation, credentials, network/WireGuard and several advisor operations. The server has these handlers; the issue is that the checked-in OpenAPI contract does not describe them. In particular, the Manager's Memory & Knowledge page currently calls implemented Core routes that are not in the stated API source of truth.

This is a project-wide contract-maintenance issue, not a reason to invent new UI endpoints. Before adding more clients or packaging workflows, reconcile the existing server routes and documented contract, preserving actual handler behavior and adding request/response schemas and tests. The route comparison is source inspection, not a live HTTP conformance test.

### Manager build and test coverage

- CMake provides two optional Qt test executables: Core API URL/client tests and model-inventory aggregation/filter tests.
- These tests do not constitute full page/widget integration coverage, installer end-to-end coverage, or a live Core/Manager compatibility test.
- The repository has a Qt 6 Manager GitHub Actions workflow using Ubuntu 24.04 and Qt 6; it configures, builds and runs the optional CTest targets when Manager paths change.
- The push workflow run returned for the inspected `romy/main` commit was the Go test workflow. No Manager workflow run was returned for that commit; because the Manager workflow is path-triggered, this alone does not establish a CI failure.
- No fresh local Qt build, GUI walkthrough or target-machine installer test was performed in this review.

### Recommended next sequence from the evidence

1. **Reconcile OpenAPI with the existing server first.** Document the implemented route surface, especially the already-used coder, memory and knowledge endpoints. Do not change route semantics just to fit an incomplete contract.
2. **Run the existing Manager CI/build on the exact current source and add page/API contract tests.** Then perform a live walkthrough on ZN2.
3. **Validate the active Installer Wizard end to end** against the documented partition-only rules, privilege boundary, service/config creation and rollback/error reporting. Keep the unused `SetupWizardDialog` untouched until its status is established.
4. **Complete the missing independent service integrations** (Romy-Know storage API and Python runtime-root API) through their owning services and versioned contracts; the current Memory & Knowledge page is not a substitute for the independent Library.
5. **Add the system-engineering controls that belong in Manager** only after Core owns the operations: repeatable diagnostics, structured logs, backup/restore verification, build/test environment visibility and packaging-target status.
6. **Keep code editing in Romy-Face's existing coding workspace** unless the owner explicitly chooses another surface. Manager should configure and supervise the system capabilities rather than create a competing coding authority.

## 8. Review limits

This Manager review is read-only source inspection of GitHub `main` at `e18aade8a8ad10fc4f4306f00a0b868d6b19ff69`. It did not change application source, run a build, execute tests, launch the GUI, exercise the installer, call the live ZN2 Core API or modify any local system state. All implementation and runtime claims above are bounded by that evidence.
