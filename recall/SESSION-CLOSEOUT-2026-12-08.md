# Session closeout — 2026-12-08

This is the durable resume note for the session. The controlling owner
directives remain in [PROJECT-DIRECTIVES.md](PROJECT-DIRECTIVES.md); this file
records the work and verified state, not a replacement rulebook.

## Binding owner directive

Romy is self-contained and may interact with or use only resources she owns
across their entire lifecycle. For non-owned local models, tools and apps,
Romy may passively observe presence and basic identifying metadata only.
No probing, health checks, API/HTTP requests, CLI execution, library calls,
private application/store/workflow inspection, connection, use, inference,
inventory queries, routing, assignment, operational monitoring, configuration,
installation over, update, repair, start, stop or removal.

**Discovery creates an opportunity to offer; it does not create permission to
act.** Import offers belong in Manage only, never the conversational Face
interface. The user may decline; import and leave the original in place; or
import and request removal of the original only after Romy verifies that the
Romy-owned copy is complete and usable. Import establishes ownership only over
the imported copy. There is no Level 1–4 model, equivalent tier system or
separate external API-use permission.

## Work completed

### Documentation

- Aligned the application repository documentation with the full-lifecycle
  ownership directive on `romy-prime/romy`,
  `feature/connector-api-foundation`.
- Added the append-only patch
  `docs/patches/0001-2026-12-08-owner-lifecycle-resource-boundary.patch`
  and its index in that repository.
- Updated the workbench connector, runtime, model-store, migration, Manager,
  routing and build-status documentation. Earlier external-use descriptions
  were retained only as historical/superseded records where appropriate.
- Updated this repo's `recall/CURRENT-STATE.md` and created this resume note.
  The controlled `recall/PROJECT-DIRECTIVES.md` was not changed in this
  closeout.

### Isolated implementation corrections

Repository: `romy-prime/-romy-workbench`, branch
`feature/connector-api-foundation`.

- `bd1c3a6289cfabf8c1724c28776ec37ce103c1b0`: connector execution, provider
  inventory and catalogue paths reject non-owned registrations. No external
  Ollama/llama.cpp inventory or inference requests.
- `ebe0728c17cf47b9aaf3e8ef220875a56a8f4fab`: runtime startup checks local
  port occupancy without sending a request to an existing listener.
- `94af541a646af585bc38e09d7ca3727134b66e80`: removed system-wide Ollama
  process/environment scanning and the associated process-guard implementation
  from store migration.

GitHub Actions **Go tests run #13 passed** on
`94af541a646af585bc38e09d7ca3727134b66e80`.

## Verified repository heads at closeout

| Repository | Branch | HEAD |
|---|---|---|
| `romy-prime/romy` | `feature/connector-api-foundation` | `dd957bbfa0aead815e4a2b0c776fd65f84cd56cd` |
| `romy-prime/-romy-workbench` | `feature/connector-api-foundation` | `165abe0f87d254d31696bef2f87c736d23bacff0` |
| `romy-prime/romy-docs` | `main` | `57db3e07d186a9699dd3df25f4ee2d3848c4e078` (before this note was committed) |
| `romy-prime/romycore` | `main` | `398750db244bfdf86ac14f771dda1a3a3d45f204` |

No application source was promoted from the workbench. No RomyCore packaging
changes were made. No local checkout/worktree status or synchronization with
the owner's Gentoo machine was verified; no local tests were run.

## Outstanding work — do not mark ownership enforcement complete

1. Implement passive local-resource discovery and the Manage-only import
   workflow, including decline / import-and-retain / import-and-remove choices.
   Removal is a separate explicit choice after successful copy verification.
2. Core currently relies on `management=managed` as its ownership gate.
   That flag alone does not prove Romy installed or imported the resource.
   Implement a verifiable ownership-establishment path before claiming the
   directive is fully enforced. A registration, URL, executable path or
   connector definition is not proof by itself.
3. The whole-store migration CLI no longer inspects processes, but source-path
   ownership is not mechanically verified. Restrict it to verified Romy-owned
   stores; it is not the external-resource import workflow.
4. Before promoting any workbench source, re-check current branch heads,
   active build layer, worktree isolation and project change controls. Preserve
   existing work; no destructive reset/revert.

## Resume instruction

Resume Connector API Foundation from the verified workbench branch. Address
verifiable ownership establishment and the Manage import workflow while
preserving the full-lifecycle rule. Do not reopen the rejected Level 1–4 or
external-use design. Re-fetch live refs before further edits.
