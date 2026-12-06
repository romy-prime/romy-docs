# Proposed Romy knowledge, learning, and context architecture

**Recorded:** 2026-12-06  
**Status:** Owner-proposed architecture; working design, not yet a finalized implementation contract.

The owner proposed three separate Romy components: `romy-know`, `romy-learn`, and `romy-think`. A dedicated small context-manager model, approximately in the 0.5B-parameter class, should handle backlog processing and context housekeeping for Romy.

These components form a lifecycle, but they have different responsibilities and should not collapse into one subsystem.

## Component responsibilities

### `romy-know` — knowledge-base integration

The integration layer through which Romy connects to and works with its knowledge bases.

Its responsibility is to provide a consistent boundary for locating, querying, reading, and applying approved knowledge across the knowledge stores Romy supports. Concrete backend types, protocols, and initial integrations are not decided yet.

`romy-know` owns knowledge-base integration and access. It is not the live-session retention policy and is not the active context-selection engine.

### `romy-learn` — live-context retention and knowledge updates

The retention mechanism that captures live context and turns suitable material into durable knowledge.

The proposed flow:

1. Capture relevant session context in real time.
2. Keep the current session's material available while the session is active.
3. Detect that the session has been idle for a configurable sufficient interval.
4. Batch-process the captured session material rather than repeatedly committing every transient fragment as permanent knowledge.
5. Decide which information belongs in which long-term knowledge base, using integrations provided by `romy-know`.
6. Preserve the original source material. Do not silently overwrite an original fact, document, or prior knowledge entry.
7. Apply confirmed changes as traceable, applicable diffs, revisions, or overlays linked to the original. Preserve confirmed alternatives and disagreements as alternatives rather than destroying the earlier record.

A useful record should retain provenance: where it came from, when it was observed, which session or source supports it, whether it is confirmed or tentative, what source/version it applies to, and what prior record it changes or qualifies.

The design should distinguish at least:
- new information;
- a correction or changed value;
- a confirmed alternate or conflicting interpretation;
- a tentative claim that is not yet ready for long-term promotion;
- duplicate or superseded material.

The idle-triggered batch is a processing and consolidation boundary, not the only durability boundary. Important context should be checkpointed safely to persistent storage during the session so a crash, power loss, or unexpected shutdown does not destroy everything still waiting in RAM.

### `romy-think` — active context engine

The context engine that manages the material available to Romy's reasoning and inference systems. It should know what is currently relevant, where context resides, and how to retrieve or stage context as active work changes.

The owner proposed three storage tiers:

| Tier | Medium | Intended role | Initial retention intent |
|---|---|---|---|
| Hot | RAM-backed filesystem | Immediate working context and active session material | Short-lived; capacity-bounded |
| Warm | Dedicated Romy context folder on SSD | Persistent, frequently useful context and recent session material | About three months by default |
| Deep | Dedicated Romy deep-storage area on HDD | Older retained context, history, and lower-frequency reference material | Long-term, subject to retention policy |

The SSD tier should retain material for approximately three months before normal aging moves it to HDD. This is a default aging policy, not an unconditional deletion rule. Pinned, unusually useful, or still highly pertinent material can remain on SSD longer. Material should be eligible for promotion back to a hotter tier when it becomes relevant again.

The tier manager should use explicit metadata and policy, not merely file age. Candidate signals include last access, recurrence, relevance to current projects, owner pinning, importance, provenance quality, and whether content is still referenced by newer knowledge records. The exact scoring policy is undecided.

## Dedicated context-manager model

A small model, approximately in the 0.5B-parameter class, should act as a specialized context-management worker for `romy-think`.

Its intended workload is the high-volume, lower-cost processing around the context engine, not primary user-facing inference. Responsibilities may include:

- draining and organizing context-processing backlogs;
- segmenting session streams into coherent units;
- generating compact summaries and retrieval-oriented descriptions;
- classifying material by topic, project, type, and likely destination;
- detecting near-duplicates and related records;
- identifying candidate corrections, additions, and conflicting alternatives;
- preparing candidate diffs or knowledge updates for `romy-learn`;
- estimating relevance and suggesting retention or tier changes;
- maintaining queue state and reporting work that requires a larger model or human confirmation.

The small model should not independently turn uncertain claims into confirmed knowledge, overwrite original records, or bypass access and retention policy. It proposes structured results; deterministic validation and `romy-learn` decide what can be committed. Ambiguous, contradictory, high-impact, or low-confidence material should be escalated to a more capable model or left pending.

The context manager is a worker inside the `romy-think` system, not a fourth top-level subsystem and not a replacement for Romy's main reasoning models. Its exact model, quantization, context length, inference backend, and scheduling policy remain undecided.

## Storage and safety considerations

A strict 4 GB RAM working tier is the initial target. On Linux, a size-limited `tmpfs` is a safer default than `ramfs`: tmpfs supports a configured size ceiling and can use swap, while ramfs has no configurable size limit. Whether the final deployment uses tmpfs, another RAM-backed mechanism, or a hybrid is still an implementation decision.

The RAM tier is a cache/working set, not the only copy of important session data. Maintain a persistent write-ahead/checkpoint mechanism on SSD so abrupt shutdowns do not lose unprocessed context. On restart, the manager should recover incomplete work from the durable queue and resume idempotently.

Storage policies should include:
- bounded RAM usage and back-pressure when the hot tier is full;
- atomic writes and recoverable queue checkpoints;
- content hashes or stable record IDs to avoid duplicate ingestion;
- versioned, append-only source records and traceable derived records;
- configurable idle detection and batch thresholds;
- SSD aging and HDD demotion with pin/importance overrides;
- promotion of frequently used HDD records back to SSD;
- integrity checks and an explicit retention/deletion policy;
- observability for queue depth, age, tier occupancy, failed jobs, and pending confirmations.

A failed summary or indexing job must not delete its source data. A failed tier move must leave at least one valid copy. A model-generated summary is a derived aid; the original conversation/source record remains the evidence.

## Proposed end-to-end flow

1. Session events enter the live context stream.
2. `romy-think` makes current context available to active reasoning and checkpoints durable source records.
3. The context-manager model processes housekeeping and backlog tasks asynchronously within bounded resource limits.
4. After the configured idle interval, `romy-learn` batches suitable session material for consolidation.
5. The context manager proposes classifications, summaries, links, and candidate diffs.
6. `romy-learn` applies confirmation and provenance policy; approved knowledge changes are committed through `romy-know` integrations without overwriting original material.
7. `romy-think` ages or promotes context between RAM, SSD, and HDD according to retention and relevance policy.

## Decisions still open

- Exact definition and duration of session idleness.
- Exact 0.5B-class model and its inference runtime.
- Whether the context manager is continuously resident or scheduled on demand.
- Exact representation of source records, derived summaries, alternatives, and diffs.
- Knowledge-base adapters and their transaction/versioning capabilities.
- SSD and HDD paths, filesystem layout, quotas, backup policy, and encryption requirements.
- Relevance score and pinned/pertinent retention rules.
- Which classes of change require user confirmation and which may be automatically applied under deterministic rules.

This document records the proposed direction only. Do not treat these elements as implemented or validated until they are designed, built, and tested.


### Linux RAM-backed storage note

For the initial Linux implementation, prefer a size-limited `tmpfs` mount over `ramfs` as the default hot-tier filesystem. The kernel documentation explains that `tmpfs` supports configurable size limits and may use swap, while `ramfs` has no configurable size limit and does not use swap. A block RAM disk such as `brd` (`/dev/ram*`) is a different mechanism: it is a fixed-size block device initialized at boot and does not swap.

The proposed 4 GB value is a maximum working-tier capacity, not 4 GB permanently reserved at boot. Actual RAM pressure, swap policy, memory available to inference, and the machine's memory budget must be considered before setting it. The final choice should be confirmed against the ZN2 kernel/configuration and workload.

Reference: [Linux kernel tmpfs documentation](https://www.kernel.org/doc/html/latest/filesystems/tmpfs.html).


## Context manager placement and ownership

The context manager is an internal manager component of `romy-think`, following the same manager pattern used for Romy's Model Manager and Tool/App Manager. It is **not** a fourth top-level knowledge subsystem, a separate Romy product, or an independent service.

The responsibility split is:

- `romy-think` owns context policy, the active working set, tier placement/aging, context retrieval for reasoning, and the context-manager lifecycle.
- The context manager owns the specialized context-processing workflow: durable backlog, queue state, scheduling, batching, retries, cancellation/interruption handling, status and diagnostics.
- The approximately 0.5B-class model is a worker used by the context manager for classification, summarization, deduplication, relevance suggestions, and candidate diff preparation. The model is not itself the manager and does not own authoritative state.
- Deterministic manager logic enforces storage quotas, provenance, access permissions, confirmation requirements, atomic writes, and retention rules. Model output is advisory and must pass validation before it can change durable knowledge.
- The manager exposes its work through Romy's existing manager/job/status conventions rather than inventing a parallel supervision or job system.

This is the same architectural idea as the existing manager components: a subsystem owns a bounded responsibility and its lifecycle, while specialized models and tools are managed workers behind its interface. It should integrate with Romy's existing Core orchestration instead of introducing a second supervisor.

## Relationship between romy-know and the independent Knowledge Library

`romy-know` is Romy's knowledge-base integration layer. It connects Romy's knowledge workflows to supported knowledge-base services through their documented interfaces.

The existing Knowledge Library architecture remains an independent service with its own database, source connectors, document ingestion engine, indexing, durable ingestion jobs, storage, API, CLI, administration interface, backups, and lifecycle. Romy is a client of that service; it must not reach into or own the library's database, content files, or ingestion queue.

Accordingly:

- `romy-know` owns Romy's side of the integration, connection management, retrieval requests, and the mapping of Romy knowledge operations to supported knowledge-base APIs.
- The Knowledge Library owns its own document/source ingestion and indexing jobs.
- `romy-learn` owns Romy's live-session retention and the decision to prepare confirmed, provenance-preserving knowledge updates for an appropriate knowledge base.
- `romy-think` and its context manager own the active context stream, processing backlog, and working-set tiers.

The idle-triggered batch in `romy-learn` must not bypass a knowledge base's API or directly mutate its database. Where the target knowledge base supports immutable versions or append-only records, use those mechanisms; where it supports updates, preserve the original and link a confirmed diff/revision/alternate through the documented API. The exact API capabilities of each target must be checked rather than assumed.
