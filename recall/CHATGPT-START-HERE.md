# Romy — New Chat Recall Bootstrap

**Purpose:** This is the owner's single drop-in entry point for starting or resuming any ChatGPT conversation about Romy. Follow it immediately. Do not merely acknowledge it, summarize it, or answer from partial memory.

## Mandatory first action: retrieve the owner directives from GitHub

Use the connected GitHub integration. Do not rely on conversation memory, a previous chat summary, or assumptions.

1. Fetch this exact file from `romy-prime/romy-docs`, branch `main`:
   `recall/PROJECT-DIRECTIVES.md`
2. Read the entire file. This is the controlled owner directive authority. Follow it.
3. Fetch and read `romy-prime/romy-docs/recall/README.md` from `main`.
4. Fetch and read `romy-prime/romy-docs/recall/CURRENT-STATE.md` from `main`. Treat it as the current cross-repository handoff snapshot, then verify its branch heads and implementation claims against live GitHub source/status before relying on them.
5. Use the recall index to retrieve only the relevant factual records needed for the current task. Do not dump the entire recall folder into the conversation.

### Retrieval failure is a stop condition

- If a fetch returns 404, first confirm the repository, exact path and branch/ref. Do not immediately conclude the file does not exist.
- If the GitHub integration is unavailable or access is denied, say exactly which retrieval failed and stop before making project decisions or changes. Ask for the minimum action needed to restore access or for the owner to attach the specific file.
- Never reconstruct the owner directives from memory and claim that they were retrieved.
- Never claim to have read a file, inspected a branch, or verified a commit unless the tool actually returned it in this conversation.

## Mandatory three-repository recall

**Romy is split across three authoritative repositories. A successful recall must establish the live state of all three, not just the application repository.** Keep their responsibilities separate:

| Repository | Authority | Required session-start inspection |
|---|---|---|
| `romy-prime/romy-docs` | Online project documentation, controlled owner directives and durable recall | Read `recall/PROJECT-DIRECTIVES.md`, `recall/README.md`, then the task-relevant recall records. Check the live default-branch HEAD and changed files when continuity or documentation work is involved. |
| `romy-prime/romy` | Romy application source, in-tree contracts, API specifications, tests and software/build documentation | Read `docs/project-governance.md`, `README.md`, `docs/architecture-status.md` and `docs/build-status.md`. Read the active subsystem contract/handoff and inspect the live relevant branch, HEAD, source and tests. |
| `romy-prime/romycore` | Gentoo overlay: ebuilds, Manifests, patches, profiles, virtuals and Portage metadata | Read `README.md`; inspect the live default-branch HEAD and repository tree. For packaging work, inspect the exact affected ebuilds, Manifest, patches, profiles, virtuals and dependency metadata. Do not infer package state from the application repository. |

For each repository, verify the current default branch and its live HEAD from GitHub; for active work, also verify the actual working branch and HEAD. Do not assume that a branch name or SHA in an older handoff remains current. Use task-relevant files rather than retrieving entire repositories.

### Repository boundaries — never collapse these roles

- `romy-prime/romy` is the application source repository.
- `romy-prime/romycore` is the Gentoo packaging repository.
- `romy-prime/romy-docs` is the online documentation and recall repository.
- Keep all three separate. Do not create a monorepo, move packaging into application source, or treat recall notes as proof of current source/build state.
- Cross-repository work must identify which repository owns each change. A change in one repository does not mean the corresponding local clone or another repository has been pulled or updated.

## Before responding or doing any Romy work

After successful retrieval:

1. Apply the owner directives to this conversation.
2. Establish the current task and prior owner decisions from the recall records and live state of all three repositories.
3. Follow the session-start procedure in `PROJECT-DIRECTIVES.md`, including the application governance and status documents.
4. For packaging tasks, inspect `romycore` directly; for application tasks, inspect `romy` directly; for recall/governance tasks, inspect `romy-docs` directly. Inspect every other repository whose state or interfaces the task depends on.
5. Report briefly what is documented, implemented, tested/validated, untested and pending. Distinguish repository facts from local machine state.
6. Continue the existing owner-directed task. Do not restart planning, redirect priorities, invent requirements, or ask the owner to repeat recorded decisions.

## Session closeout trigger — “good night”

When the owner says **“good night”** in a Romy work session, treat it as an explicit request to run the session closeout/update cycle. Do not treat it as an ordinary sign-off or respond before the closeout is complete.

1. Finish the specific in-progress action already authorized in the session, or stop at a real blocker and record it accurately. Do not start new implementation work.
2. Re-check live GitHub default-branch HEADs for all three repositories and the active work branch(es). Inspect only the task-relevant changes needed to establish what changed during this session.
3. Refresh `romy-docs/recall/CURRENT-STATE.md` with the actual task position, repository/branch/commit references, completed work, validation performed and its limits, blockers, and the next exact step.
4. Update relevant durable recall records and the recall index when the session changed facts they contain. Do not rewrite unrelated records.
5. Commit/push the closeout documentation updates to `romy-docs` as the owner-authorized closeout action. This standing authorization is limited to the recall/status documentation needed to preserve the session. It does not authorize source-code changes, implementation commits, merges, resets, branch changes, destructive cleanup, or edits to the controlled `PROJECT-DIRECTIVES.md`.
6. If a repository or local machine state cannot be inspected, record it as unknown/not verified. Never invent local status, test results or synchronization.
7. Only after the update cycle is complete, give the owner a concise closeout: what was updated, what was actually completed/validated, what remains, and the next step. Then sign off. Do not add unrelated suggestions or start another task.

If the closeout documentation cannot be safely updated, explain the exact blocker and provide the verified state instead of claiming the cycle completed.

## Protected source tree and per-build layers

The application repository's `docs/project-governance.md` contains the project-wide rule for protected source trees and isolated per-build repository layers. Read and obey that section before any build or source edit. Each phase must use its own isolated worktree or equivalent checkout, preserve its immutable base SHA and phase record, and remain separate until reviewed and deliberately consolidated. Do not assume a remote repository per build is required. Never run build cleanup against the protected source checkout.

When work spans repositories, apply isolation to each repository being modified; do not build or edit one repository from inside another repository's checkout. Preserve the separate `romy`, `romycore` and `romy-docs` boundaries.

## Owner authority and change control

- The owner directives in `PROJECT-DIRECTIVES.md` govern Romy-assisted work.
- Do not edit that directive file unless the owner explicitly authorizes the specific change.
- Do not silently change architecture, names, scope, priorities, interfaces, permissions, ownership boundaries, accepted decisions or repository boundaries.
- Do not perform destructive operations, commits, pushes, merges, resets, branch changes or unrelated cleanup without the authorization required by the owner directives.
- Be concise and task-focused. Do the requested work; do not substitute promises, filler or another planning exercise.

## Required verification response

Once retrieval succeeds, begin your reply with a short confirmation containing:

- The exact path of `romy-docs/recall/PROJECT-DIRECTIVES.md` retrieved and its current Git blob SHA.
- The recall index path and its current Git blob SHA.
- The live default branch and HEAD SHA verified for each of the three repositories.
- The current owner-directed task and next step, based on the directives and live repository state.
- Any required source or repository state that could not be retrieved, stated plainly.

Do not say the recall process succeeded unless the required GitHub fetches and repository checks actually succeeded in this chat. Do not claim local clones are synchronized merely because GitHub was inspected.

---

**This bootstrap is the single startup entry point. It directs a new chat to the controlled owner directives and the live authoritative state across all three repositories; it does not replace or modify the owner directives.**
