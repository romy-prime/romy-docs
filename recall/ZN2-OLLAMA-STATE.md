# ZN2 Ollama runtime and shared-store state

**Last recorded validation:** 2026-12-06  
**Application baseline:** Romy v12.5

These are machine-specific observations, not universal defaults. Recheck them after service, package, or configuration changes.

## Romy-managed production endpoints

Romy Core manages three production Ollama endpoints:

| Runtime registration | Port | Build / backend |
|---|---:|---|
| `ollama-local` | 11434 | CUDA |
| `ollama-legacy-11435` | 11435 | Vulkan |
| `ollama-legacy-11436` | 11436 | CPU |

All three use the same model-store path:

`/srv/models/providers/ollama/models`

The three endpoints were observed as `managed`, `running`, and `auto-start=yes`, launched as children of Romy Core under the `romycore` service identity (UID 996; service groups include `render` and `video`).

## Deliberately external test endpoint

`ollama-test-11437` on port 11437 is an external v10 test-Core endpoint. It runs under the legacy `ollama` user and is intentionally not registered as a Romy v12.5 managed runtime. It must not be migrated into Core management as a cleanup step. The v12.5 migration boundary is documented in the application source at `docs/zn2-runtime-migration.md`.

The external endpoint shares the configured model store. Its provider-lock status was not verified, so it must be treated as an unverified external writer. Do not claim that the shared store is protected against every writer while 11437 is active without verifying its provider implementation separately.

## Provider-side model-store lock

The tested provider patch for Gentoo Ollama 0.40.18 uses an exclusive Linux `flock(2)` on an open file descriptor for the effective model-store directory itself. It locks the directory inode; it does not create a lock file.

The current provider marker is:

`X-Romy-Model-Store-Lock: flock-directory-v1`

The tested provider patch SHA-256 is:

`9e7b2db4b107a672cf0e81f3807bab6d8cd08a38eab41c827a14a1cabee65547`

It protects provider-side mutating operations: pull, push, create, blob upload, copy, delete, and startup repair/pruning. Reads and inference are not locked.

Romy discovery recognizes both `flock-v1` and `flock-directory-v1` markers for compatibility. This does not mean the two lock designs interoperate: the legacy lock-file design and the current directory-inode design lock different objects. Do not mix incompatible provider lock implementations on one shared physical model store.

## Romy Core coordination versus provider coordination

Romy's Core-level store coordinator serializes managed operations submitted through that Core. It does not protect direct provider HTTP API calls, a separate Core with a different state directory, or an external process that bypasses Core.

The provider directory-inode lock is the second layer: it coordinates cooperating Ollama processes and direct API mutations using the same physical model-store directory inode. The external 11437 process remains outside the verified managed-endpoint test result.

## Migration lock alignment and execution state

The standalone Romy Ollama store migration utility was changed to lock the destination model-store directory inode, matching the current provider patch. This allows migration and provider mutations using the directory-inode protocol to coordinate on the same kernel lock, without creating a lock file.

The storage package tests passed after this change. The Core and store-migration binaries were rebuilt from the updated source.

**The actual legacy-store migration copy has not been run.** The ZN2 legacy model-store copy remains a separately approved maintenance operation. Its plan is read-only; execute only in a deliberate maintenance window after all consumers of both source and destination stores are accounted for. The utility preserves the source and does not remove old model data.

## Runtime validation limits

An external process held an exclusive lock on the shared directory and submitted mutation requests to each of the three managed endpoints. Six mutation routes were exercised across all three endpoints (18 lock-wait checks total). Each request waited for the lock and then returned HTTP 400 for the deliberately invalid test payload.

This validated that those request paths waited on the lock. It did **not** validate successful real model mutations, nor did it separately validate startup repair/pruning under contention. Do not describe those as tested by this check.

The 11437 external endpoint was intentionally outside this managed-endpoint validation. Its discovery inspection had a process-permission limitation and was not evidence of a production endpoint failure.
