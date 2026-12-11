# Project recall

This directory preserves important context that is easy to lose between development sessions. It is a working project memory, not a substitute for reading current source or checking live machine state.

## New-chat startup

**Drop this file into a new ChatGPT conversation to begin Romy recall:**
[CHATGPT-START-HERE.md](CHATGPT-START-HERE.md) — permanent, repository-hosted startup instructions. It directs the assistant to retrieve the controlled owner directives and recall index from GitHub, then follow the mandatory project session-start procedure. Update this bootstrap when the owner changes the startup/retrieval workflow; never use it as a substitute for the owner directives.

## Mandatory owner directives

**Before any Romy recall or project work, read
[PROJECT-DIRECTIVES.md](PROJECT-DIRECTIVES.md) first.** It is the controlled
owner directive file for ChatGPT-assisted work. Its contents must not be
changed without the owner's explicit permission. This index does not replace
or duplicate those directives.

## Current baseline and repository state

- [Current project state](CURRENT-STATE.md) — live handoff snapshot: active task, repository heads, verified implementation/validation status, blockers and exact next step. Refreshed during the session closeout cycle triggered by “good night”.
- [Documentation patch history](patches/README.md) — sequential, append-only unified diffs for recall-document changes.
- [Project baseline](PROJECT-BASELINE.md) — the three-repository split, package identity rules, virtual-provider model, original `setpkg` status, and runtime architecture.
- [Repository import status](REPOSITORY-IMPORT-STATUS.md) — current GitHub state, imported overlay inventory, validation boundaries, and source-document reconciliation still needed before the `romy` source import.

## Gentoo packaging references

- [Provider and eselect pattern](GENTOO-PROVIDER-AND-ESELECT-PATTERN.md) — the agreed Wine virtual / eselect distinction, repository management, Romy package identities, GGML subslot guidance, live ebuild intent, and `setpkg` preservation.
- [Gentoo package alternatives](GENTOO-PACKAGE-ALTERNATIVES.md) — detailed references to the Gentoo Wine virtual, `eselect-wine`, and `eselect-repository` examples.
- [Python/PyVista pipeline dependencies](PYVISTA-PIPELINE-DEPENDENCIES.md) — locally maintained `scooby`, `pyvista`, and `pyvista-validation` packages and their uncertain future use.
- [Retired experiments](RETIRED-EXPERIMENTS.md) — DreamzInColor, Romy-AI, and Frag-AI history; explicitly separates retired names from current package scope.

- [Knowledge, learning, and think architecture](KNOWLEDGE-LEARNING-THINK-ARCHITECTURE.md) — proposed `romy-know`, `romy-learn`, `romy-think`, the 0.5B-class context-management worker, and the RAM/SSD/HDD context lifecycle.
- [Installer, configuration, and multi-tier memory architecture](INSTALLER-CONFIG-MEMORY-ARCHITECTURE.md) — owner-approved first-run installer model, partition-only storage safety, `/etc/romycore.conf` + `/etc/romycore.d/` hierarchy, portable `romy.service`, and 5-layer modality-preserving memory/context design.

## ZN2 runtime and shared storage

- [ZN2 Ollama state](ZN2-OLLAMA-STATE.md) — managed production endpoints, external test endpoint boundary, the directory-inode provider lock, test limits, and legacy-store migration status.

## Record-keeping rules

Prefer concise factual records and distinguish:

- **Decision** — an agreed design or naming choice.
- **Current state** — what the source or machine is configured to do.
- **Validated** — behavior that was actually tested, including the test limits.
- **Not validated / pending** — work that must not be described as complete.
- **Historical** — facts that were true at a particular point but may have changed.

Do not store credentials, access tokens, private keys, or other secrets here. Operational observations should include when and where they were checked, because process IDs, filesystem inode numbers, and machine state can change.
