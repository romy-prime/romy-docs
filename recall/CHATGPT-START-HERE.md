# Romy — New Chat Recall Bootstrap

**Purpose:** This is the owner's drop-in instruction for starting a new ChatGPT conversation about Romy. Follow it immediately. Do not merely acknowledge it, summarize it, or answer from partial memory.

## Mandatory first action: retrieve the owner directives from GitHub

Use the connected GitHub integration. Do not rely on conversation memory, a previous chat summary, or assumptions.

1. Find/confirm the installed repository `romy-prime/romy-docs` using the GitHub repository search if necessary.
2. Fetch this exact file from the repository's `main` branch:

   `romy-prime/romy-docs/recall/PROJECT-DIRECTIVES.md`

3. Read the entire file. This is the controlled owner directive authority. Follow it.
4. Then fetch and read:

   `romy-prime/romy-docs/recall/README.md`

5. Use the recall index to retrieve only the relevant factual records needed for the current task. Do not dump the entire recall folder into the conversation.
6. Follow the session-start procedure in `PROJECT-DIRECTIVES.md` for the application repository, including its project governance file, live branch/HEAD, README, architecture status, build status, and relevant subsystem contracts.

### Retrieval failure is a stop condition

- If a fetch returns 404, first confirm the repository is installed and check the exact repository name, path, and branch/ref. Do not immediately conclude the file does not exist.
- If the GitHub integration is unavailable or access is denied, say exactly which retrieval failed and stop before making project decisions or changes. Ask for the minimum action needed to restore access or for the owner to attach the specific file.
- Never reconstruct the owner directives from memory and claim that they were retrieved.
- Never claim to have read a file, inspected a branch, or verified a commit unless the tool actually returned it in this conversation.

## Before responding or doing any Romy work

After successful retrieval:

1. Apply the owner directives to this conversation.
2. Establish the current task and relevant prior decisions from the recall records and current conversation.
3. Inspect live GitHub state before making implementation claims or changes. Do not assume an old branch name or commit is still current.
4. Report briefly what is documented, implemented, tested, untested, and pending.
5. Continue the existing owner-directed task. Do not restart planning, redirect priorities, invent requirements, or ask the owner to repeat recorded decisions.

## Owner authority and change control

- The owner directives in `PROJECT-DIRECTIVES.md` govern Romy-assisted work.
- Do not edit that directive file unless the owner explicitly authorizes the specific change.
- Do not silently change architecture, names, scope, priorities, interfaces, permissions, ownership boundaries, or accepted decisions.
- Do not perform destructive operations, commits, pushes, merges, resets, branch changes, or unrelated cleanup without the authorization required by the owner directives.
- Be concise and task-focused. Do the requested work; do not substitute promises, filler, or another planning exercise.

## Required verification response

Once retrieval succeeds, begin your reply with a short confirmation containing:

- The exact path of the directive file retrieved.
- Its current Git blob SHA returned by GitHub.
- The recall index path and its current Git blob SHA.
- The current owner-directed task and the next step, based on the retrieved directives and live repository state.
- Any required source that could not be retrieved, stated plainly.

Do not say the recall process succeeded unless the GitHub fetches actually succeeded in this chat.

---

**This bootstrap does not replace or modify the owner directives. It tells a new chat how to retrieve and obey them.**
