# Romy — Current Project State

**Purpose:** The live handoff snapshot for resuming Romy work. Read this after `PROJECT-DIRECTIVES.md` and `README.md`, as directed by `CHATGPT-START-HERE.md`.

**Last refreshed:** 2026-12-11 (pre-reboot session closeout — see [SESSION-CLOSEOUT-2026-12-11.md](SESSION-CLOSEOUT-2026-12-11.md))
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
| `romy-prime/romy-docs` | Online documentation, owner directives and durable recall | `main` | `1f1c537d1204807a5825af62e86877d0e916d7c5` | `main` | `1f1c537d1204807a5825af62e86877d0e916d7c5` |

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


## Session closeout verification — 2026-12-07 (good-night trigger)

This closeout supersedes the earlier session snapshots above. It was performed
under the standing session-closeout authorization recorded in this file. The
controlled owner-directives file was read and was not modified.

### Live repository state checked

- `romy-prime/romy`:
  - `main`: `3086787356c0caaa350803705d046d0dc8e2d1c9`
  - `feature/connector-api-foundation`: `81cd68dbc8dac3c2c9da8a68332a26e0313a0c61`
- `romy-prime/romycore` `main`:
  `398750db244bfdf86ac14f771dda1a3a3d45f204`
- `romy-prime/romy-docs` `main`, before this closeout commit:
  `1f1c537d1204807a5825af62e86877d0e916d7c5`
- Private phase repository `romy-prime/-romy-workbench`,
  `feature/connector-api-foundation`:
  `59fbe1dca8c6986e3300b53541953521df78f44a`

The production application branch remains at its prior baseline. The connector
implementation reviewed below is in the separate private workbench; it has not
been promoted to `romy-prime/romy`. The workbench is an isolated phase layer,
not a replacement for the three canonical repository responsibilities.

### Connector implementation and validation

- The workbench contains the typed `inference.generate` and text-only,
  non-streaming `inference.chat` v1 contracts; Ollama and llama.cpp native
  HTTP/JSON translations; Core routes; OpenAPI definitions; and `romyctl`
  calls through Core.
- Enabled external Ollama and llama.cpp registrations can use those implemented
  operations without transferring process, model-store or lifecycle ownership.
  llama.cpp inventory is limited to the model(s) its server reports as served.
- GitHub Actions run #7 passed the full `go test ./...` workflow on code commit
  `a40fc84e30d439674fa09d0a10ef589272f16dbe`.
- GitHub Actions run #10 passed the full `go test ./...` workflow on workbench
  head `59fbe1dca8c6986e3300b53541953521df78f44a`. The commits after the code
  commit are documentation-only.
- The owner ran `gofmt`, `git diff --check` and `go test ./...` on ZN2/Gentoo
  after pulling workbench commit `23e7018b8876d42beeda5c0c43c97eacf3bf3185`;
  all completed successfully.
- That local formatting pass left seven tracked paths modified. Their exact
  diffs were not reviewed or committed. The local checkout has not been
  rechecked since the workbench advanced with documentation-only commits, so
  its current HEAD, dirty state and synchronization remain unverified. Preserve
  those modifications; do not reset or discard them.
- No live request to the owner's production Ollama or llama.cpp services has
  yet been validated. The automated endpoint tests use simulated HTTP servers.
  Do not describe real-model chat as tested.

### Review findings — pending, not yet changed

1. The native HTTP client follows redirects by default. The configured URL is
   checked as loopback, but redirect destinations are not checked before the
   next request. Enforce redirect safety before treating the loopback boundary
   as complete.
2. The execution registry accepts an endpoint-registry instance, while the
   built-in adapters obtain the global built-in endpoint registry directly for
   transforms. The current static built-in setup works, but this bypasses the
   injected resolver and weakens the extensible registry boundary.
3. REST handlers classify errors using substring matching. Unsupported
   operations and upstream model/request errors can be mapped to a generic
   `502` rather than distinct typed outcomes. Replace string classification
   with typed errors and explicit status mapping.
4. The Ollama chat profile marks the native binding `streaming: true`, while
   this common operation explicitly sends `stream: false`. Clarify whether
   this field describes endpoint capability or this operation's execution mode.
5. The executable connector slice currently demonstrates HTTP/JSON inference
   adapters for Ollama and llama.cpp. The selected ecosystem also includes CLI,
   library, Python-runtime and artifact-handler integrations; these must not
   be represented as implemented by the current HTTP adapter. No MCP server
   implementation is present in the workbench tree yet, although REST/OpenAPI
   and MCP are required interfaces to the same Core operations.

These are review findings, not completed fixes. No code was changed during the
review or closeout.

### Exact next step

Continue the active Connector API Foundation in this order:

1. Harden redirect handling so every request destination remains within the
   allowed local boundary.
2. Make built-in adapters use the shared endpoint-registry dependency supplied
   by Core rather than independently resolving through a global singleton.
3. Introduce typed connector/transport errors and explicit HTTP status mapping.
4. Clarify the semantics of the profile streaming metadata and align its tests.
5. Re-run the full Go suite and then validate `inference.chat` against a real,
   enabled local Ollama instance on ZN2. Do not assume an instance ID or model;
   obtain them from live Core inventory at test time.
6. Continue the wider connector contract/integration work, including the
   non-HTTP integration mechanisms and the shared Core/MCP interface, without
   implying they are covered by the current proof slice.

No application-source or Gentoo-packaging changes were made by this closeout.
No local checkout was modified, and no destructive or lifecycle operation was
performed. The recall index already links to this current-state file; no index
change was needed.

## Updating this record

- Update this file when a meaningful project state change occurs: task position, branch/HEAD, implementation status, validation, blocker or next step.
- Record the date, repository, branch and exact commit SHA for each snapshot.
- Distinguish **decision**, **documented**, **implemented**, **tested/validated**, **not validated**, **pending** and **historical**.
- Verify all three GitHub repositories when refreshing the cross-repository state. Do not claim local clones are synchronized unless their local branch/status is checked.
- Keep this file concise and factual. Do not put secrets here.
- Do not edit `recall/PROJECT-DIRECTIVES.md` without the owner's explicit authorization. This status file does not override the owner directives or in-tree governance.

## Session closeout verification — 2026-12-08 (good-night trigger)

This closeout was required by the explicit session-closeout procedure in
`CHATGPT-START-HERE.md`. The owner had requested that the documentation
alignment work resume in the morning; no application or packaging edits were
made during this closeout.

### Live GitHub repository state checked

All three canonical repositories report `main` as their default branch.

| Repository | Default branch HEAD | Active/relevant branch | Branch HEAD |
|---|---|---|---|
| `romy-prime/romy-docs` | `246f19f3abcf265a2924f1bf042a8d3732e76a6a` before this closeout commit | `main` | same pre-closeout HEAD |
| `romy-prime/romy` | `3086787356c0caaa350803705d046d0dc8e2d1c9` | `feature/connector-api-foundation` | `81cd68dbc8dac3c2c9da8a68332a26e0313a0c61` |
| `romy-prime/romycore` | `398750db244bfdf86ac14f771dda1a3a3d45f204` | no separate active branch verified | — |

The private phase repository `romy-prime/-romy-workbench` branch
`feature/connector-api-foundation` was also checked at
`59fbe1dca8c6986e3300b53541953521df78f44a`. This does not change the
three-repository authority split.

### What was actually completed in this session

- Retrieved and read `recall/CHATGPT-START-HERE.md`,
  `recall/PROJECT-DIRECTIVES.md`, `recall/README.md` and this current-state
  record from `romy-docs/main`.
- Re-checked the three canonical repository default-branch heads, the active
  application branch and the private workbench branch against GitHub.
- Re-read the application governance file and inspected the live application
  README, architecture status, build status, Connector API Foundation and
  ecosystem-scope documents on `feature/connector-api-foundation`.
- No source, application documentation or Gentoo packaging file was changed in
  `romy`, `romycore` or the private workbench. The earlier edit-preparation
  attempts failed before any GitHub write.
- No build or test was run as part of this closeout. No new validation is
  claimed. Local clone HEADs, dirty state, worktree isolation and synchronization
  remain **not verified**.

### Corrected owner resource boundary — 2026-12-08

The owner explicitly stated the governing boundary: **“Romy manages Romy. She
touches nothing else.”** The controlled owner directives have now been corrected
to remove the assistant-introduced Level 1–4 model and the permission to probe
or operate unimported external resources.

The authoritative rule is now recorded in
`recall/PROJECT-DIRECTIVES.md`, section 5:

- Romy operates only resources she owns, installs or explicitly imports into
  her managed environment.
- Default local discovery is passive and metadata-only. A discovered,
  unimported resource is informational only; discovery, an executable, open
  port, URL or configuration is not permission to probe or use it.
- Romy does not call external APIs/HTTP endpoints, run health checks or CLIs,
  inspect private processes/environments/stores/workflows, or invoke, route
  through, start, stop, configure, update, modify or delete unimported
  resources.
- Manage is the explicit path to install Romy's own instance or import a
  selected local resource. Import copies and verifies the copy; the original
  remains unless separately authorized for cleanup.
- The Level 1–4 model and equivalent operational tier systems are not part of
  Romy's design.

**Verified GitHub change:** `romy-prime/romy-docs`, `main`; commit
`6b3b23dc9f45e15453ca6ffd4a1093e56f93b0e0`; resulting directive blob
`2b4ab317934f3a303e0c585ef753883189f62977`.

### Remaining dependent application-documentation conflict

The application branch still contains assistant-introduced Level 1–4 / external
use language in `docs/architecture-status.md`,
`docs/connector-api-foundation.md`, `docs/ai-ecosystem-api-scope.md`,
`docs/build-status.md` and `README.md`. Those statements are not owner
requirements and must not be treated as the target design or as implementation
gaps. They remain to be reconciled against the corrected owner directive on
the application branch. No application source or application documentation
was changed as part of this correction.

### Documentation change-history directive

The owner directed that documentation alterations be preserved as sequential,
append-only unified diffs beside the original documents, with an index, so the
full change chain remains reviewable. This closeout adds the first recall-side
patch record under `recall/patches/`. Apply the same convention to future
application documentation changes under `docs/patches/`. Never rewrite or
remove an earlier patch.

### Exact next step

Resume the already-authorized documentation-alignment task on
`romy-prime/romy`, branch `feature/connector-api-foundation`, from its
verified HEAD above. First obtain the specific owner authorization needed to
reconcile section 5 of `romy-docs/recall/PROJECT-DIRECTIVES.md` with the later
passive-discovery/Manage-import boundary. Then align the dependent application
documents to that rule, preserving accurate historical implementation facts
and Ollama-specific functionality, and create a numbered unified diff beside
the docs for every alteration. Do not change application code, run builds, or
claim tests passed as part of that documentation task.


## Owner directive clarification — 2026-12-08

The owner explicitly confirmed this as a full, binding Romy directive:

**Discovery creates an opportunity to offer; it does not create permission to act.**

The owner further clarified that Romy is self-contained and may interact with
and use only resources she owns. This restriction applies to the entire
resource lifecycle, not merely connection. For resources she does not own,
Romy may passively observe presence/basic identifying metadata only. She may
not probe, query, connect to, use, route through, assign, monitor operationally,
configure, install over, update, repair, start, stop, or remove them.

The user-authorized Manage import flow is now explicit in
`recall/PROJECT-DIRECTIVES.md`, section 5:

- Discovered local models/utilities/resources may be offered for import in
  **Manage only**, not through the conversational Face interface.
- The user may decline, import and leave the original installation untouched,
  or import and request removal of the original.
- If removal is selected, Romy must first verify the Romy-owned import is
  complete and usable. No removal is automatic or implied.
- Import establishes ownership only over the imported copy/installation; it
  does not transfer ownership of the original.

**Verified directive update:** `romy-prime/romy-docs`, `main`; commit
`8b46a4b67a04415c1521b04bd85d2bc1b1d2561c`; resulting directive blob
`41cdf90b51b75df65af1bdf405b273aaa00f6ea6`.

**Append-only patch:** `recall/patches/0004-2026-12-08-full-lifecycle-boundary-and-manage-import-choice.patch`;
indexed in `recall/patches/README.md`. No earlier patch was changed.

The application branch `romy-prime/romy`,
`feature/connector-api-foundation`, was verified at
`81cd68dbc8dac3c2c9da8a68332a26e0313a0c61`. Its dependent documents still
contain conflicting Level 1–4 and external-resource-use language. Application
documentation has not yet been updated in this step. No application source,
packaging source, local checkout or tests were changed or run.


## Owner lifecycle boundary — implementation and documentation follow-through (2026-12-08)

This section supersedes the earlier "Remaining dependent application-documentation
conflict" and "Exact next step" notes above. The owner directive is binding:
Romy is self-contained and may interact with or use only resources she owns
across their entire lifecycle. Non-owned local resources are passive
presence/basic-metadata observations only. **Discovery creates an opportunity
to offer; it does not create permission to act.** Import offers belong in
Manage, never the conversational Face interface. The user chooses whether to
decline, import and leave the original in place, or import and remove the
original after the Romy-owned copy is verified.

### Verified repository state

| Repository | Branch | Verified HEAD | Result |
|---|---|---|---|
| `romy-prime/romy` | `feature/connector-api-foundation` | `dd957bbfa0aead815e4a2b0c776fd65f84cd56cd` | Application documentation aligned; no application source changed |
| `romy-prime/-romy-workbench` | `feature/connector-api-foundation` | `165abe0f87d254d31696bef2f87c736d23bacff0` | Isolated implementation and phase documentation updated |
| `romy-prime/romy-docs` | `main` | `6e74bf9404793330385ed379856306f4d0151074` before this update | Owner directive and recall |
| `romy-prime/romycore` | `main` | `398750db244bfdf86ac14f771dda1a3a3d45f204` | No packaging changes |

The owner directive is recorded in `recall/PROJECT-DIRECTIVES.md`, section 5.
Its verified update is `romy-docs` commit
`8b46a4b67a04415c1521b04bd85d2bc1b1d2561c`, blob
`41cdf90b51b75df65af1bdf405b273aaa00f6ea6`. Its append-only patch is
`recall/patches/0004-2026-12-08-full-lifecycle-boundary-and-manage-import-choice.patch`.

### Application documentation alignment

The application branch documentation was aligned across the README and the
architecture, build-status, connector, ecosystem, Manager, model, provider,
runtime and routing contracts. The old Level 1–4 model and external-interface
use policy were removed as target design. Historical implementation facts
were retained where appropriate and labeled as historical/superseded.

Append-only unified diff:
`romy-prime/romy/docs/patches/0001-2026-12-08-owner-lifecycle-resource-boundary.patch`,
indexed by `romy-prime/romy/docs/patches/README.md`.

No application implementation source was changed or promoted to
`romy-prime/romy`; this was a documentation-only application-repository
change.

### Isolated workbench implementation corrections

The active workbench branch received these source corrections:

- `bd1c3a6289cfabf8c1724c28776ec37ce103c1b0`: connector execution, provider
  model inventory and catalogue paths reject non-owned registrations. External
  Ollama/llama.cpp endpoints are not queried for inventory or inference.
- `ebe0728c17cf47b9aaf3e8ef220875a56a8f4fab`: runtime startup checks local
  port occupancy without sending a request to an existing listener.
- `94af541a646af585bc38e09d7ca3727134b66e80`: removed system-wide Ollama
  process/environment scanning from store migration and removed the associated
  process-guard implementation/tests. The migration utility no longer inspects
  non-owned processes or reads their environments.

GitHub Actions **Go tests run #13 passed** on source commit
`94af541a646af585bc38e09d7ca3727134b66e80`. This validates the full Go test
workflow for the code state after these corrections. It does not validate
local ZN2 hardware, a real inference workload, or the not-yet-built Manage
import UI/API.

Workbench phase documentation was aligned, including historical labeling of
the prior external-use implementation. Latest verified workbench branch HEAD:
`165abe0f87d254d31696bef2f87c736d23bacff0`.

### Remaining enforcement gaps — do not claim complete ownership enforcement

1. The Manage passive-discovery/import workflow is not implemented. The
   required user choices (decline; import and retain original; import and
   remove original after verification) still need implementation.
2. The Core ownership gate currently relies on the provider runtime
   `management=managed` registration. That flag is not, by itself, proof that
   Romy installed or imported the runtime. The documentation now states that
   registration alone does not establish ownership; the implementation still
   needs an explicit, verifiable ownership-establishment path before this
   boundary can be claimed complete. Do not treat a configured/managed flag,
   URL, executable path or connector definition as independent proof.
3. The whole-store migration CLI no longer inspects processes, but its source
   path ownership is not yet mechanically verified. It is documented for
   Romy-owned stores only; do not use it to import a non-owned store. The
   Manage import workflow must own that path.
4. Original-source removal after import must remain a separate explicit user
   choice and must occur only after successful verification of the Romy-owned
   copy. No automatic cleanup is permitted.

### Local and validation state

- GitHub Actions Go tests run #13 passed as noted above.
- No local checkout, worktree isolation, dirty state, or synchronization was
  verified in this pass. Do not assume the owner's Gentoo checkout has these
  commits.
- No application source was promoted, no Gentoo packaging was changed, and no
  real external service was queried or used during this work.
- Continue from the verified live branch heads above; re-check refs before
  making any further change.


## Session closeout — 2026-12-08 evening

The owner reaffirmed that the resource-ownership rule is a binding directive,
not a suggestion or a topic for negotiation. This closeout records the work
performed in this session and supersedes any earlier session note that says
the dependent application documentation still needed alignment.

### Binding resource rule

Romy is self-contained. She may observe non-owned local models, tools and
applications only to the extent of passive presence/basic identifying
metadata. If she does not own a resource, that is the limit: no probing,
health checks, API/HTTP requests, CLI execution, library calls, private
application/store/workflow inspection, connection, use, inference, inventory
queries, routing, assignment, operational monitoring, configuration, install
over, update, repair, start, stop or removal.

**Discovery creates an opportunity to offer; it does not create permission to
act.** Import offers belong in Manage only, never the conversational Face
interface. The user may decline, import and leave the original in place, or
import and request removal of the original only after Romy verifies the
Romy-owned copy is complete and usable. Import establishes ownership only over
the imported copy, not the original. There is no Level 1–4 model, equivalent
tier system, or separate external API-use permission.

### Work completed and repository state

- `romy-prime/romy-docs`, `main`: owner directive is in
  `recall/PROJECT-DIRECTIVES.md`, section 5. This session updated
  `recall/CURRENT-STATE.md` and added
  `recall/SESSION-CLOSEOUT-2026-12-08.md`. Do not edit the controlled
  directive file without following its change-control section.
- `romy-prime/romy`,
  `feature/connector-api-foundation`, verified HEAD
  `dd957bbfa0aead815e4a2b0c776fd65f84cd56cd`: documentation aligned with
  the owner rule. The application repo has the append-only patch
  `docs/patches/0001-2026-12-08-owner-lifecycle-resource-boundary.patch`,
  indexed in `docs/patches/README.md`. This was documentation-only; no
  application source was promoted or changed.
- `romy-prime/-romy-workbench`,
  `feature/connector-api-foundation`, verified HEAD
  `165abe0f87d254d31696bef2f87c736d23bacff0`: isolated implementation and
  phase documentation were updated. Source correction commits:
  - `bd1c3a6289cfabf8c1724c28776ec37ce103c1b0` — reject non-owned connector
    execution and model inventory; no external Ollama/llama.cpp inventory or
    inference requests.
  - `ebe0728c17cf47b9aaf3e8ef220875a56a8f4fab` — runtime startup checks local
    port occupancy without sending a request to an existing listener.
  - `94af541a646af585bc38e09d7ca3727134b66e80` — remove system-wide Ollama
    process/environment scanning and associated process-guard implementation
    from store migration.
- GitHub Actions **Go tests run #13** completed with conclusion
  `success` on source commit
  `94af541a646af585bc38e09d7ca3727134b66e80`.
- `romy-prime/romycore`, `main`, verified HEAD
  `398750db244bfdf86ac14f771dda1a3a3d45f204`: no packaging changes.
- No local checkout/worktree state or Gentoo-machine synchronization was
  verified. No local tests were run. Do not assume the isolated workbench
  source commits are present in the owner's local checkout or the application
  repository.

### Remaining work and limitations

1. Implement passive local-resource discovery and the Manage-only import
   workflow, including decline / import-and-retain / import-and-remove choices.
   Removal must remain a separate explicit choice after successful copy
   verification.
2. **Ownership proof is not complete.** Core currently uses a
   `management=managed` runtime registration as its gate. That flag alone
   does not prove Romy installed or imported the resource. A verifiable
   ownership-establishment path is still required before claiming the
   directive is fully enforced. Do not treat registration, a URL, executable
   path or connector definition as proof by itself.
3. The whole-store migration CLI no longer inspects processes, but it does not
   yet mechanically verify ownership of its source path. Keep it restricted
   to verified Romy-owned stores. It is not the external-resource import path.
4. Do not promote isolated workbench source to `romy-prime/romy` without
   checking the active build layer, current refs and the project's change
   controls. Preserve all existing work; no reset/revert or destructive cleanup.

### Resume point

Resume the owner-directed Connector API Foundation work from the verified
workbench branch. First address the missing, verifiable ownership-establishment
path and the Manage import workflow. Keep the full-lifecycle rule above as the
controlling requirement. Do not reopen the rejected Level 1–4 or external-use
design. Re-fetch live branch heads before further edits.

Session ended at the owner's request; the owner said they were not feeling
well. No additional project decisions are inferred from that statement.

---

## Session closeout — 2026-12-10

See [SESSION-CLOSEOUT-2026-12-10.md](SESSION-CLOSEOUT-2026-12-10.md) for the complete handoff record.

### Verified repository heads (2026-12-10)

- `romy-prime/romy` (`main`): `bbe57a518f4f3ca3abb394f141a37b08d84cfe02`
- `romy-prime/-romy-workbench` (`feature/connector-api-foundation`): `bbe57a518f4f3ca3abb394f141a37b08d84cfe02`
- `romy-prime/romycore` (`main`): `6c9fdbd93d72b157d1b0c2aff3fae1c2b6722ce8`
- `romy-prime/romy-docs` (`main`): updated with this closeout and `SESSION-CLOSEOUT-2026-12-10.md`

### Key milestones completed & validated on 2026-12-10

- Consolidated workbench into `romy` `main` and cleaned up all 16 historical `romy-dev*` directories and stale worktree.
- Packaged `sci-ml/romy-9999`, `sci-ml/romy-meta-9999`, and `sci-ml/romy-llama-cpp-9999` in `romycore` (`pkgcheck scan` = 0 findings).
- Validated live ZN2 `emerge` of `sci-ml/romy-9999`, `romy.service` supervising all 3 managed Ollama instances (`11434`, `11435`, `11436`), live SSE token streaming via `POST /api/v1/pipelines/execute/stream`, and `romyctl models gguf` (`/srv/models/providers/llama.cpp/models`).
- Implemented managed `llama.cpp` runtime supervision + pure-Go GGUF header parser/scanner (`b02b9aa`) and managed ComfyUI connector + `media.image.generate` pipeline + **Romy-Face** inline image Studio (`bbe57a5`), passing all 19 Go packages with `-race` and Qt 6 `manager/` build + `ctest`.

### Immediate resume steps

1. Verify `sci-ml/romy-llama-cpp-9999` emerge finished on ZN2 (`cuda vulkan rocm openmp -opencl`, `gfx1036`, Zen 5 CPU flags).
2. Re-emerge `sci-ml/romy` on ZN2 (`emerge -1av sci-ml/romy && systemctl restart romy.service`) to pick up ComfyUI (`bbe57a5`).
3. Live smoke-test managed `llama-server` / ComfyUI, then choose next track (Romy-Face Markdown + chat persistence, or Manager managed-import + verifiable ownership).

---

## Session closeout — 2026-12-11 (pre-reboot checkpoint)

See [SESSION-CLOSEOUT-2026-12-11.md](SESSION-CLOSEOUT-2026-12-11.md) for the complete handoff record.

### Verified repository heads (2026-12-11, 02:24 EST)

- `romy-prime/romy` (`main`): `63c0ed09d618c8276d1d49c06137b22b3c5c0e93` (synced)
- `romy-prime/-romy-workbench` (`feature/connector-api-foundation`): `63c0ed09d618c8276d1d49c06137b22b3c5c0e93` (synced)
- `romy-prime/romycore` (`main`): `3d1dc7f` (synced)
- `romy-prime/romy-docs` (`main`): updated with late-night closeout in `SESSION-CLOSEOUT-2026-12-11.md`

### Key milestones completed & validated on 2026-12-10/11

- **Live ZN2 3-tier `llama.cpp` validation PASS:** `llama-cuda` (`CUDA0` RTX 4060, `:8080`), `llama-igpu` (`Vulkan1` Ryzen 9 9950X iGPU, `:8081`), and `llama-cpu` (Zen 5 AVX-512 CPU, `:8082`) all ran under `romy.service` and streamed SSE tokens cleanly (`ROCm0` `gfx1036` NaN-logit failure documented; `Vulkan1` validated).
- **Live ZN2 Manage-only import & ownership ledger PASS (`46c181b`):** Preview, approved copy + SHA-256 + GGUF v3 header verification, separate post-verification `remove-source`, and runtime attestation (`Verified: 5, Failed: 0`, external `11437` untouched).
- **Track 2 & `romy-manager` desktop entry (`afcb3eb`, `romycore` `3d1dc7f`):** Romy-Face Markdown + syntax-highlighted code copy, SQLite saved chat sessions (`dev-db/sqlite:3` in `romy-9999.ebuild`), `chat.general` tuning, and `romy-manager.desktop` + SVG icon (`desktop-file-validate` = 0 hints, `pkgcheck scan` = 0 findings).
- **Phases 2 & 3 (`f0a51bd`, live ZN2 endpoints PASS):** Core hardware VRAM discovery, `coach.advise` capability, Advisor & hardware-gated Sources Catalog API (`GET /api/v1/advisor/{setup,catalog,matrix}`, `POST /api/v1/advisor/recommend`), and dark-slate sidebar rewrite of Qt 6 `romy-manager`.
- **Unified single-root storage & 4-step Coach Setup Wizard (`46861ce`, `93684d4`, `63c0ed0`, automated tests PASS, live ZN2 emerge pending):** Core unified storage tree (`<root>/{models,contexts,comfyui,runtimes,workspace}`), `POST /api/v1/advisor/setup/{preview,apply}`, automatic Coach assignment (no manual user assignment), duplicate-pipe fix, Qt 6 `SetupWizardDialog`, and Qt `&&` label escaping.

### Exact resume point tomorrow

1. **Resolve portable/reproducible storage access for `romy.service` (NO hardcoded per-machine paths or manual systemd drop-ins):** Review `packaging/systemd/romy.service` (`ProtectHome` / `ProtectSystem` / `ReadWritePaths`) and runtime ownership so any user on any machine can pick any storage root (such as `/home/ai_ssd` and `/home/ai_hdd` on ZN2) cleanly through the Setup Wizard without per-machine systemd drop-in hacks.
2. Address any remaining "one root path" wizard UX adjustments from the owner.
3. Emerge updated `sci-ml/romy` on ZN2, verify `romy.service` starts cleanly with `/srv/models` retired, and live-test the Coach Setup Wizard + Romy-Face.
