# Recall documentation patch history

This is an append-only sequence of unified diffs for changes to documents in
`recall/`. Each patch applies to the base commit recorded below and preserves
the exact text-level change. Never rewrite, renumber, or remove an earlier
patch.

| Patch | Date | Base commit | Documents | Purpose |
|---|---|---|---|---|
| [0001 — good-night closeout](0001-2026-12-08-good-night-closeout.patch) | 2026-12-08 | `246f19f3abcf265a2924f1bf042a8d3732e76a6a` | `recall/CURRENT-STATE.md`, `recall/README.md` | Record verified repository state, documentation conflict, next step and the diff-history convention. |

| [0002 — correct resource boundary](0002-2026-12-08-correct-resource-boundary.patch) | 2026-12-08 | `728f7e46f21444e37804389ddb602e593825bf41` | `recall/PROJECT-DIRECTIVES.md`, `recall/CURRENT-STATE.md` | Remove assistant-introduced Level 1–4 / external-resource-use policy and record the owner's Romy-only boundary. |

| [0003 — verified resource-boundary diff](0003-2026-12-08-verified-resource-boundary-diff.patch) | 2026-12-08 | `728f7e46f21444e37804389ddb602e593825bf41` | `recall/PROJECT-DIRECTIVES.md`, `recall/CURRENT-STATE.md` | Verified full-file unified diff for the owner-authorized correction. |

| [0004 — full lifecycle boundary and Manage import choice](0004-2026-12-08-full-lifecycle-boundary-and-manage-import-choice.patch) | 2026-12-08 | `f965830e0e2a55944e24478703cdc7c87d7c2a97` | `recall/PROJECT-DIRECTIVES.md` | Make non-owned resources observation-only across their entire lifecycle; make import offers Manage-only and require the user's explicit import/original-retention/removal choice. |

**Patch note:** Entry 0002 is retained unchanged as required by the append-only history rule, but its generated hunk ordering is not a valid application patch. Use 0003 as the authoritative, verified diff for this correction.

| [0005 — session closeout](0005-2026-12-08-session-closeout.patch) | 2026-12-08 | `e18c389917e1240aa484955c9e91b1c84891c0e6` | `57db3e07d186a9699dd3df25f4ee2d3848c4e078` | `recall/CURRENT-STATE.md`, `recall/SESSION-CLOSEOUT-2026-12-08.md` | Record the full-lifecycle directive, verified repository state, implementation corrections, test result, outstanding enforcement gaps and resume point. |
