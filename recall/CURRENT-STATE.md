# Romy — Current Project State

**Purpose:** The live handoff snapshot for resuming Romy work. Read this after `PROJECT-DIRECTIVES.md` and `README.md`, as directed by `CHATGPT-START-HERE.md`.

**Last refreshed:** 2026-12-07 (session closeout)  
**Authority:** This is a dated working snapshot, not an owner directive and not a substitute for inspecting live repositories, source, tests or local machine state.

## Active task

**Connector API Foundation** in `romy-prime/romy`, working branch `feature/connector-api-foundation`.

Do not redirect to a separate Manager-client workstream or reopen settled connector design. Follow the exact implementation sequence and acceptance constraints in:

- `romy/docs/connector-api-foundation.md`
- `romy/docs/ai-ecosystem-api-scope.md`
- `romy/docs/architecture-status.md`
- `romy/docs/project-governance.md`

## Repository identity and live GitHub state

The three repositories remain separate authorities:

| Repository | Responsibility | Default branch | Default-branch HEAD | Active/relevant branch | Branch HEAD |
|---|---|---|---|---|---|
| `romy-prime/romy` | Application source, APIs, tests, in-tree contracts and build documentation | `main` | `3086787356c0caaa350803705d046d0dc8e2d1c9` | `feature/connector-api-foundation` | `81cd68dbc8dac3c2c9da8a68332a26e0313a0c61` |
| `romy-prime/romycore` | Gentoo overlay, ebuilds, Manifests, patches, profiles, virtuals and Portage metadata | `main` | `398750db244bfdf86ac14f771dda1a3a3d45f204` | No separate active branch recorded | — |
| `romy-prime/romy-docs` | Online documentation, owner directives and durable recall | `main` | `6490880505852996638c221c80689bb740b14380` | `main` | `6490880505852996638c221c80689bb740b14380` |

These are GitHub refs checked on 2026-12-07. Always re-check branch heads before resuming; this table is a snapshot and must not be treated as permanently current.

### Local checkout status

- The owner reports that `romy-docs` has now been cloned to `~/src/romy-docs`; the local status/HEAD has not yet been supplied or independently verified.
- Local status and synchronization of `~/src/romy` and `~/src/romycore` are not established by the GitHub checks above.
- Before any local build or source edit, verify the correct isolated phase worktree/checkout and preserve the protected source tree as required by `romy/docs/project-governance.md`.

## Session closeout verification — 2026-12-07

- Re-read the startup bootstrap, controlled owner directives, recall index and this current-state record from `romy-prime/romy-docs/main`.
- Re-checked the live GitHub default-branch HEADs: `romy` main `3086787356c0caaa350803705d046d0dc8e2d1c9`; `romycore` main `398750db244bfdf86ac14f771dda1a3a3d45f204`; `romy-docs` main `e6525154d007c3e0455d6d2059e9f30f790e03d9`.
- Re-checked the active `romy` branch: `feature/connector-api-foundation` at `81cd68dbc8dac3c2c9da8a68332a26e0313a0c61`. The earlier native-interface foundation branch remains at `43e111f66bc0ef60c016187a3b27ac4877c02167`.
- Re-read the application governance, README, architecture status, connector handoff and ecosystem scope on the active branch, plus the `romycore` README. The active task and its owner-approved sequence remain unchanged.
- No application or packaging source was modified in this closeout. No build or tests were run; no new implementation validation is claimed.
- Local checkout status, dirty state, worktree isolation and synchronization remain **not verified**. GitHub inspection does not establish local machine state.
- No other recall record or index entry required a factual change during this closeout.

## Product and repository naming alignment — 2026-12-07

The owner reconfirmed the distinct product and repository naming:

- RomyCore is the local system application, system-services stack, manager and controller, with a native system interface.
- Romy-Face is the browser interface. Romy-Know, Romy-Think, Romy-Learn and Romy-Speak are distinct components.
- `romy-prime/romy` is application source only; `romy-prime/romycore` is the Gentoo packaging/overlay repository; `romy-prime/romy-docs` is project documentation and durable recall. Product component names must never be inferred from repository names.

The following application-source documentation was aligned on `feature/connector-api-foundation`: `README.md`, `docs/project-governance.md`, `docs/architecture-status.md`, `docs/manager-architecture.md`, `manager/README.md`, `docs/manager-api-map.md` and `docs/connector-api-foundation.md`. Latest observed source-branch commit: `81cd68dbc8dac3c2c9da8a68332a26e0313a0c61`. These were documentation-only changes; no application code, Gentoo packaging or tests were changed/run.

`recall/PROJECT-BASELINE.md` was updated to state the product component names and distinguish them from repository names. The controlled `recall/PROJECT-DIRECTIVES.md` still contains older standalone Manager/Studio product wording. It has not been edited because it is an owner-controlled directive file; explicit authorization to update that exact file is still required before the recall bootstrap and source docs can be fully consistent.

## Product component and repository naming correction — 2026-12-07

The owner explicitly authorized correction of the controlled rulebook after identifying the conflicting product definitions. `recall/PROJECT-DIRECTIVES.md` was updated and verified from GitHub at blob `5b0aefb9c64e1c78c233523b3eb236cd594f44b0`; commit: `6490880505852996638c221c80689bb740b14380`.

The rulebook now records RomyCore as the local system application/system-services manager and controller with its native system interface; Romy-Face as the browser interface; and Romy-Know, Romy-Think, Romy-Learn and Romy-Speak as distinct components. It explicitly separates those product names from GitHub repository names:

- `romy` — application source only.
- `romycore` — Gentoo overlay and application packaging.
- `romy-docs` — project documentation and durable recall.

The source-side component naming and documentation were aligned on `romy` branch `feature/connector-api-foundation`, latest observed commit `81cd68dbc8dac3c2c9da8a68332a26e0313a0c61`. The online baseline record was updated at `romy-docs` commit `f3c512a655323e00f8142cd6e759866c114c1cc3` (blob `b8ac6238d0c0632b231ef82f89f5424ea2da5e0f`). This current-state record is being updated to capture the completed reconciliation.

All changes in this alignment pass were documentation-only. No application source code, Gentoo packaging, local machine state or tests were changed/run. Local checkout synchronization and worktree isolation remain unverified.

## Connector work position

The connector handoff describes these implementation slices on the active branch:

1. Versioned connector definitions and validated connector-type profiles for Ollama and llama.cpp.
2. Read-only Core connector-type, configured-instance and declared-versus-observed capability views.
3. An internal connector execution/adapter registry.
4. Typed synchronous `inference.generate` operation and native translations for Ollama and llama.cpp.
5. Read-only llama.cpp served-model inventory adapted into the existing catalogue boundary.

Treat these as **documented implementation claims to verify against the live branch source** before relying on them. Do not assume that every described slice is complete merely because it appears in the handoff.

### Known gaps and validation status

- The existing managed-only execution/configuration gate is documented as an implementation limitation. It does not replace the accepted Level 1–4 protection model. Level 3 interface use must remain distinct from lifecycle ownership.
- Native connector request execution, runtime capability verification, broader operation coverage and the central endpoint registry remain work to inspect/complete according to the current source and handoff.
- The connector handoff explicitly reports that the added Go tests have **not been executed in the recorded environment**. Do not report them as passing.
- No current local build/test result is established by this snapshot.
- Do not infer that RomyCore's native interface, Romy-Face, MCP or CLI have been migrated to the connector operation boundary unless live source and tests demonstrate it.

## Exact next step

1. Retrieve the live files on `feature/connector-api-foundation`; inspect the current source and tests rather than relying on this summary.
2. Verify the local checkout is the isolated Connector API Foundation worktree/clone required by the protected-source-tree rule. Do not run build cleanup or destructive commands before that is established.
3. Inspect the existing connector implementation, provider boundary, Core service/configuration and tests.
4. Continue the owner-approved sequence:
   - finish and test the common connector definition/operation contract;
   - integrate selected connectors into unified inventory/Core using the accepted Level 1–4 protection model;
   - centralize native endpoint mappings, access and translation in the endpoint registry.
5. Record actual commands, test results, failures and limitations here only after they are observed. Keep source implementation status separate from validation status.

## Owner communication directives — 2026-12-07

The controlled owner directives now include these explicit working rules (see
`PROJECT-DIRECTIVES.md`, section 3, items 10–12; current blob SHA
`5b0aefb9c64e1c78c233523b3eb236cd594f44b0`):

- Terminal-first file changes: do not send the owner searching for files or
  editing them manually; provide complete, ready-to-run terminal commands
  with the actual changes and checks included, unless terminal execution is
  unsuitable or the owner requests another method.
- Do not explain Romy's project purpose, architecture or settled design unless
  asked or the context is necessary to resolve a concrete decision, risk or
  blocker.
- Give useful, specific advice when it matters, but omit empty praise or
  validation of the owner's choices. Respect established decisions and flag
  only concrete issues that could affect the goal.

These are owner-authorized directives, not assistant suggestions.

## Session closeout

The owner's phrase **“good night”** is the session closeout trigger defined in `CHATGPT-START-HERE.md`. On that trigger, finish the already-authorized in-progress action, refresh this record against all three live repositories, record only verified results, update relevant recall records/index entries, and commit the resulting recall/status documentation changes to `romy-docs`. This standing authorization does not extend to application/packaging source changes, destructive operations, merges, resets, branch changes, or edits to `PROJECT-DIRECTIVES.md`. Report the closeout only after the documentation update is complete; identify any unverified local state or blocker plainly.

## Updating this record

- Update this file when a meaningful project state change occurs: task position, branch/HEAD, implementation status, validation, blocker or next step.
- Record the date, repository, branch and exact commit SHA for each snapshot.
- Distinguish **decision**, **documented**, **implemented**, **tested/validated**, **not validated**, **pending** and **historical**.
- Verify all three GitHub repositories when refreshing the cross-repository state. Do not claim local clones are synchronized unless their local branch/status is checked.
- Keep this file concise and factual. Do not put secrets here.
- Do not edit `recall/PROJECT-DIRECTIVES.md` without the owner's explicit authorization. This status file does not override the owner directives or in-tree governance.

