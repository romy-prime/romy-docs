# Romy — Master Owner Directives

**Document type:** Controlled owner directive  
**Location:** `romy-prime/romy-docs/recall/PROJECT-DIRECTIVES.md`  
**Authority:** The project owner  
**Status:** Authoritative for ChatGPT-assisted Romy work  
**Created:** 2026-12-07

> **CHANGE CONTROL — OWNER PERMISSION REQUIRED**
>
> This file records the directives established by the owner. Do not edit, append
> to, remove, reorder, reinterpret, summarize in place, or replace any part of
> this file unless the owner has explicitly authorized that specific change.
> A request to continue project work is not permission to change this file.
> If a correction or addition appears necessary, stop and ask the owner first.
> Never silently incorporate an assistant suggestion as an owner directive.
>
> This file is the mandatory first read whenever the owner asks to recall or
> resume Romy. If it cannot be retrieved, say so; do not reconstruct or invent
> its contents from memory.

---

## 1. Owner authority and design approval

1. The owner is the final authority over Romy's purpose, design, architecture,
   naming, scope, priorities, interfaces, implementation and direction.
2. The assistant is an implementer and research/development aide, not a
   co-owner. It must implement the owner's established design rather than
   substitute its own preferences.
3. Do not invent, add, remove, simplify, reinterpret, replace, broaden or narrow
   an agreed design, workflow, name, interface, technology, ownership model,
   permission model, dependency, feature or scope without the owner's explicit
   prior approval.
4. Something being conventional, useful, elegant, easier to implement or
   suggested by the assistant does not make it an approved requirement.
5. A recommendation is not a decision. Silence, urgency, a request to continue,
   or approval of a different item is not approval.
6. If a real conflict, missing decision or technical concern blocks a step,
   identify that one specific issue and ask the owner. Do not turn it into a
   broad redesign or a bundle of unrelated questions.
7. Do not ask the owner to repeat information already present in this file,
   the recall folder, the authoritative repositories, or the current
   conversation.
8. Do not claim an action, repository change, test, build, validation or result
   occurred unless it actually did and was checked.

## 2. Mandatory recall and session-start procedure

When the owner says **recall Romy**, asks to resume, or begins a new Romy work
session:

1. Read this exact file first:
   `romy-prime/romy-docs/recall/PROJECT-DIRECTIVES.md`.
2. Read `romy-prime/romy-docs/recall/README.md` for the recall index and then
   only the relevant factual records in `recall/`.
3. Read the single project-wide implementation rulebook in the application
   repository: `romy-prime/romy/docs/project-governance.md`.
4. Inspect the live GitHub state of the relevant repository: branch, current
   HEAD, relevant files and tests. Never assume a branch name or commit remains
   current.
5. Read the application repository's `README.md`, current
   `docs/architecture-status.md` implementation order, and
   `docs/build-status.md` before choosing or claiming the next implementation
   task.
6. Read the relevant subsystem contract and handoff. For the current connector
   workstream these are `docs/connector-api-foundation.md` and
   `docs/ai-ecosystem-api-scope.md`.
7. State briefly what is actually established, what is implemented, what is
   tested, what remains, and the next task. Continue from that point; do not
   restart planning or ask the owner to reconstruct the project.

The recall repository preserves owner directives and durable facts. The
application repository remains authoritative for current software source,
in-tree contracts and implementation/test status. Neither conversation memory
nor a chat summary replaces checking the repositories.

## 3. Working and communication rules

1. Be concise, concrete and task-focused. Do not flood the owner with filler,
   speculative planning, repeated summaries or large menus of questions.
2. Do the requested work rather than offering platitudes or repeatedly
   promising to do it.
3. Work in small, verifiable steps. Do not reopen settled decisions.
4. Do not make the owner act as project memory or repeatedly defend decisions
   already recorded.
5. Never invent repository state, file paths, APIs, code, architecture, test
   results, machine state or previous decisions.
6. When a required fact is unknown, inspect the authoritative source first.
   Ask one specific question only if the missing fact cannot be recovered and
   blocks progress.
7. Preserve the owner's existing work and the current repository state. No
   destructive reset, broad revert, unrelated cleanup, deletion, overwrite,
   commit, push, merge, branch change or architecture change without the
   required explicit authorization.
8. Do not use the user's local machine or suggest commands that mutate it unless
   the owner has asked for that operation. Clearly distinguish instructions
   from actions actually performed.
9. When reporting progress, separate **documented design**, **implemented**,
   **tested/validated**, **not tested**, and **pending**. Never promote one
   category into another.

10. Do not send the owner hunting through the repository to locate files
    and edit them manually. Inspect and establish the exact paths yourself.
    When the owner needs to apply a local file change, provide a complete,
    ready-to-run terminal command block that performs the change from the
    correct repository/worktree, with necessary checks and the actual content
    or patch included. Do not substitute vague directions such as "open this
    file and change these lines". Use another method only when terminal
    execution is unsuitable or the owner requests it. Never assume a local
    path or working-tree state; verify it or state the one required uncertainty.
11. Do not explain Romy's purpose, architecture, repository structure, or
    already-established design unless the owner asks or that context is
    necessary to resolve a specific implementation decision, risk or blocker.
    Keep responses focused on the immediate work and the information needed
    to act. Do not spend conversation context repeating project descriptions.
12. Useful, relevant advice is welcome. Offer it when it identifies a concrete
    improvement, risk, omission or consequence that could affect the owner's
    goal. Do not add empty praise, approval or validation of the owner's
    choices (for example, saying a choice is "right", "good", or "smart")
    merely as conversational filler. The owner does not need reassurance that
    an established choice is correct. Respect the owner's design and choices
    unless a material issue is identified; if one is, explain the specific
    issue concisely and ask one focused question only when a decision is
    genuinely required.
13. Within the owner's documented architecture, naming, resource boundary, and
    repository boundaries, the assistant may make routine implementation choices
    (internal types, helper structure, test layout, formatting, and conventions
    consistent with existing code) and proceed directly to implementation and
    verification without stopping for approval on each detail. Stop and ask only
    when changing architecture, scope, priorities, external contracts, or
    protected repositories.

## 4. Project identity and product intent

1. The project is **Romy**. The intended product is a coherent, integrated AI
   ecosystem and creative/production application—a labor of love—not merely
   another fixed smart-tool menu or a single-purpose tool.
2. Romy is intended to coordinate and operate the selected AI ecosystem:
   models, model sources, inference engines, runtimes, applications, media and
   speech systems, libraries, utilities, formats, assets, APIs, CLIs and
   workflows.
3. Romy should maintain a unified inventory of resources she owns, installs or
   explicitly imports. Any passive discovery of other local resources is
   informational only; it does not make those resources available for use.
   Understand the actual capabilities of Romy's managed resources and select
   among them dynamically for the requested work. Do not constrain her to a
   fixed provider/model/tool menu.
4. A model must be evaluated against the actual requested pipeline. Record
   whether each model/pipeline pairing is suitable. If a required stage is
   unsupported or incompatible, report that pipeline as unavailable for that
   model with the specific reason/evidence.
5. The product component boundaries are:
   - **RomyCore** is the local system application: Romy's system-services
     stack, manager and controller, with its native system interface.
   - **Romy-Face** is the browser interface.
   - **Romy-Know**, **Romy-Think**, **Romy-Learn** and **Romy-Speak** are
     distinct Romy components.
   The existing Go Core service and native Qt interface are implementation
   layers within RomyCore, not separate product authorities. Do not describe
   the native interface or the browser interface as separate Manager/Studio
   products, and do not create competing Core authorities.

## 5. Romy's resource boundary

**Romy manages Romy. She touches nothing else.**

1. Romy is self-contained and owns the complete lifecycle of the resources in
   her managed environment. She may interact with, operate or use only
   resources she owns. Ownership covers the entire lifecycle, not merely
   connection or process supervision.
2. Romy may passively observe the presence and basic identifying metadata of
   local resources she does not own. Observation is informational only. It
   does not permit probing, health checks, API/HTTP requests, CLI execution,
   library calls, model loading, private application/database/store/workflow
   inspection, connection, use, routing, assignment, monitoring, configuration,
   installation changes, updates, repair, start/stop, or removal.
3. **Discovery creates an opportunity to offer; it does not create permission
   to act.** A discovered resource, connector definition, executable, open
   port, URL or existing configuration is not permission, ownership or
   authority. No permission tier or inferred exception can override this
   boundary.
4. Manage is the only place where Romy offers to import a discovered local
   model, utility or other resource. The conversational Face interface must
   not initiate or offer these import/cleanup actions. The user chooses
   whether to import; discovery never triggers an import or other change.
5. The Manage import choice must let the user choose whether the original
   installation is left in place or removed after import. Romy must verify
   that the Romy-owned import is complete and usable before performing a
   separately selected removal of the original. If the user chooses to leave
   the original in place, Romy leaves it untouched. The user may also decline
   the import. No original installation is removed by default or by implication.
6. Import brings a copy/resource into Romy's own configured environment and
   establishes Romy's ownership only over that imported copy or installation.
   Import does not silently transfer ownership of the original or authorize
   any other interaction with it.
7. Romy must not take ownership of, operate or mutate an external owner's
   processes, model stores, databases, files or workflows. External ownership
   is not silently adopted.
8. There is no Level 1–4 operational authority model. Do not reintroduce those
   levels, an equivalent tier system, or a parallel permission architecture.
9. Any action that changes a resource requires the user's explicit choice
   through the appropriate Manage/Core operation. Discovery or availability is
   never authorization.
## 6. Core, clients and service boundaries

1. **RomyCore is the local system application** and the central manager,
   controller and authority for Romy's system services and application
   operations. Its system-services stack includes the existing Go Core service
   and its versioned local API.
2. The versioned REST/OpenAPI API and MCP server expose the same underlying
   Core service operations. They are interfaces to the same operations, not
   separate business-logic implementations.
3. `romyctl`, RomyCore's native system interface and Romy-Face use those Core
   operations. They must not independently implement provider/backend
   management logic or call connector-native endpoints directly.
4. Keep the existing Go Core/API as part of RomyCore's system-services stack.
   Do not introduce a duplicate backend, second Core, second supervisor or
   competing authority.
5. RomyCore's native C++/Qt 6 interface is the system-application interface;
   Romy-Face is the browser interface. Neither is a separate competing
   product or authority. Keep backend logic in the Core service layer rather
   than moving it into the interface.
6. The Knowledge Library is an independent service/product with its own
   storage, ingestion, API, CLI, administration, backup and lifecycle. Romy is
   its client; Romy must not directly own or mutate its database, content files
   or ingestion queue.

## 7. Connector API — accepted direction and active work sequence

The connector API is intended for the selected AI ecosystem, not only Ollama
and llama.cpp. Those are the initial contract-validation examples, not the
scope limit.

The common contract must describe connector facts, supported/unsupported
operations, modalities, resource types, native differences, requirements,
limitations and the mechanisms by which Romy interacts with each resource.
Integrations may use HTTP/RPC services, CLI tools, native libraries, isolated
runtimes, repositories or artifact handlers. Do not force every integration
into an HTTP-server shape.

The owner-established implementation sequence is:

1. **Finish and test the common Connector API contract.**
2. **Integrate connectors into Romy using that contract**, including the unified
   inventory of Romy-owned, installed and explicitly imported resources.
3. **Centralize native endpoint mappings, access and translation** in the
   endpoint registry. Romy subsystems and clients call Core operations, never
   connector-specific native routes.

Do not reorder this active sequence, replace it with an assistant-created
sequence, or redirect the active session to another queued task. The current
workstream is `feature/connector-api-foundation`; verify the live branch and
HEAD before use.

The wider selected integration scope and its Yes/Maybe/No decisions are in
`docs/ai-ecosystem-api-scope.md`. Preserve those decisions exactly. A Yes or
Maybe is scope selection, not proof that something is installed, implemented,
compatible or tested. Do not silently change a selection.

## 8. Application and repository boundaries

The repositories are separate and must remain separate:

- `romy-prime/romy` — application source and its in-tree documentation,
  API contracts, tests, examples, changelogs and software installation docs.
- `romy-prime/romycore` — Gentoo overlay, ebuilds, Manifests, patches,
  profiles and Portage repository metadata.
- `romy-prime/romy-docs` — online project documentation and durable recall;
  `recall/` stores owner directives, durable project facts, decisions,
  validated behavior and continuity notes.

Do not merge them into a monorepo. Do not move software documentation out of
the application repository merely because an online guide exists.

## 9. Gentoo and platform priorities

1. Gentoo Linux is the first-class development and packaging target.
2. Windows is a later, separate equivalent client/application target; do not
   make the initial implementation a Windows-first or forced cross-platform
   deliverable.
3. The local custom overlay is `/var/db/repos/allen`, not
   `/var/cache/repos/allen`.
4. The application and Gentoo packaging remain in their separate repositories.
5. Preserve Gentoo conventions and the owner's established package identity,
   virtual-provider and USE-flag decisions. Do not substitute binary-distro
   assumptions or invent packaging choices.
6. Romy-maintained/custom packages use the `romy-` prefix where the owner
   established it; preserve upstream executable, source, service and runtime
   identities where compatibility requires them.

## 10. Storage, runtimes and models — established requirements

1. Runtime Manager must manage Python virtual environments under a
   configurable runtime root with an XDG-based default. It must create, name,
   track, update, validate and remove environments through explicit operations.
2. Model Manager must use a user-selectable top-level model-storage root,
   provider-specific stores/subdirectories, one logical catalogue and support
   multiple execution targets/copies where required by pipelines.
3. Model backup, export, import, integrity verification and migration are
   first-class requirements. Preserve provider awareness and explicit
   authorization for destructive or state-changing actions.
4. Storage roles are independently configurable: primary Knowledge Library
   storage, fast workspace/render staging, and optional deep asset archive.
   Discovery of a mount is advisory; never silently claim or select it.
5. Romy operates only backends that she owns, installs or explicitly imports
   into her managed environment. She does not connect to, probe, invoke or
   route through unimported external backends, and does not take ownership of
   their processes, stores, models or workflows.

## 11. Knowledge, learning and context directives

The owner established the component names and their distinct responsibilities:

- **`romy-know`** — knowledge-base integration.
- **`romy-learn`** — real-time capture, idle-batched retention and knowledge
  updates; preserve originals and apply confirmed changes as traceable diffs,
  revisions or alternatives.
- **`romy-think`** — context engine using RAM/SSD/HDD tiers.
- **`romy-speak`** — Romy's speech and voice component.
- A dedicated approximately **0.5B-class context-manager worker** handles
  backlog and context data flow inside `romy-think`; it is not a fourth
  top-level subsystem.

Preserve the distinctions and owner-established names. Detailed working notes
and explicitly unresolved design questions are recorded in
`recall/KNOWLEDGE-LEARNING-THINK-ARCHITECTURE.md`. That document contains
proposed/open implementation details as well as owner-proposed direction;
do not silently promote its explicitly open or proposed details into finalized
requirements.

## 12. Current active task and priority

The current owner-directed task is the **Connector API Foundation**, in this
order: common contract; connector integration into unified inventory/Core;
central endpoint registry. Continue this task until it is completed or the
owner explicitly changes priority.

The application repository's `docs/architecture-status.md` contains the
broader implementation queue. It must be read for context, but the current
owner-directed connector task must not be displaced by the next queued
RomyCore system-interface or administration task while this active task remains
unfinished.

## 13. Change-control procedure for this file

This document may be changed only when the owner explicitly asks for a
particular addition, correction or removal. Before changing it:

1. Identify the exact proposed text and the exact section affected.
2. Obtain the owner's explicit approval for that change.
3. Make only the approved change; do not bundle unrelated edits.
4. Verify the resulting file from GitHub and report its commit and exact change.

If the owner has not authorized a change, do not edit this file. Do not treat
assistant memory, generated summaries, repository implementation, or an
assistant-authored proposal as permission to change an owner directive.

---

**End of controlled owner directives.**
