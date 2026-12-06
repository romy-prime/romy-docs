# Repository and overlay import status

**Status date:** 2026-12-06  
**Current application source baseline:** Romy v12.5

This is the continuity record for the first separation/import of the Romy repositories. Treat the status below as a dated snapshot, not a claim that every package has passed a fresh Portage build.

## GitHub repositories

### `romy-prime/romy` — application source

The repository currently contains only its initial `README.md` on `main`. The v12.5 source archive has been uploaded and extracted for preparation, but the full Go source tree has not yet been committed to this repository.

When populating it, retain the source tree's own `docs/`, changelogs, `UPDATE-v12.5.md`, `api/openapi.yaml`, command documentation, tests, and `packaging/` material. These are part of the software source and its shipped/developer documentation. Do not move them out to `romy-docs`.

### `romy-prime/romycore` — Gentoo overlay

The overlay import is committed to `main`.

**Recorded main commit:** `37eb2c1c4f0f211884fac45bd5b7ed7d2428d2a2`  
**Commit message:** `Import Romy Gentoo overlay and virtual providers`

The committed tree contains:

- Portage repository metadata: `metadata/layout.conf` with `masters = gentoo` and `auto-sync = false`, plus `profiles/repo_name` set to `romycore`.
- `app-portage/setpkg` with versions 1.0.0 and 1.1.0, the original Python utility, and bash completion.
- `dev-python/scooby-0.10.0`, `dev-python/pyvista-0.49.3`, and `dev-python/pyvista-validation-0.5.0`.
- `sci-ml/romy-ggml` versions 1.0.0, 1.1.1, and 9999, with the LLVM 23 BF16 compatibility patch.
- `sci-ml/romy-ollama-0.40.18`, with the tested directory-inode provider-lock patch, upstream compatibility patches, OpenRC/systemd service files, and conf.d.
- `virtual/ggml` versions 1.0.0, 1.1.1, and 9999.
- `virtual/ollama` version 0-r1.
- `.gitignore` rules excluding generated Portage metadata cache, distfiles, and binary packages.

The custom package atoms remain distinct from upstream package atoms. The custom provider ebuilds retain upstream source names and installed runtime interfaces.

### `romy-prime/romy-docs` — online docs and recall

This repository contains online project documentation and the durable `recall/` folder. It does not replace any documentation in `romy` and is not a runtime dependency. No documentation-site generator or publishing system has been selected yet.

## Gentoo package and virtual design in `romycore`

### GGML

- Custom provider: `sci-ml/romy-ggml`.
- Upstream provider: `sci-ml/ggml`, inherited from the Gentoo master repository.
- Release ebuilds retained: 1.0.0 and 1.1.1.
- Live ebuild retained: 9999, tracking the upstream GGML Git repository. The owner confirmed this was the current version they were using; retain it rather than removing it simply because release ebuilds also exist.
- Romy uses backend-loadable shared libraries and supports the configured CPU, CUDA, OpenCL, OpenMP, ROCm, Vulkan, and BLAS build choices in the ebuild.
- The custom provider conflicts with the upstream provider because they install the same GGML library interface.

The versioned `virtual/ggml` ebuilds express an OR between the matching Romy provider and matching upstream provider, with matching ABI subslot and relevant USE-flag forwarding. The live `virtual/ggml-9999` currently selects the Romy live ebuild only.

### Ollama

- Custom provider: `sci-ml/romy-ollama-0.40.18`.
- Upstream provider: `sci-ml/ollama`, inherited from the Gentoo master repository.
- The custom ebuild uses the upstream Ollama source and distfile names, keeps `/usr/bin/ollama`, keeps the `ollama` service names, and uses the existing `ollama` user/group.
- The custom provider depends on `virtual/ggml` and conflicts with the upstream Ollama package because the runtime files and service interface collide.
- `virtual/ollama` expresses the OR between Romy's provider and Gentoo's upstream provider.

### Why use both custom atoms and virtuals

The custom atom identifies the Romy-maintained build. The virtual atom is the dependency-level capability that allows consumers to accept either the Romy build or the upstream build. These are separate roles, following the Gentoo `virtual/wine` pattern the owner supplied.

The Wine example also illustrates a separate optional concern: `eselect-wine` chooses an active installed Wine variant. That does not make an eselect selector necessary for Romy now. `eselect-repository` is different again; it manages Portage repository configuration. Romy should use Gentoo's existing `eselect repository` support to enable `romycore`.

## Items retained but not yet fully evaluated

- `app-portage/setpkg` is an original utility; do not rename it to `romy-setpkg`. The owner reports errors in the current implementation. Preserve it unchanged for now; a possible Rust or C redesign is separate future work.
- The three Python/PyVista support ebuilds are retained because they were needed in earlier pipeline work. Their future necessity is uncertain now that Romy's manager handles model lifecycle. Do not imply that they are mandatory runtime dependencies or that all must be installed.
- DreamzInColor and romy-ai appear in the archive only as old Portage metadata-cache records; the ebuilds and package files are absent. Frag-AI is an earlier abandoned attempt described by the owner, not a package in the archive. These are historical context, not active packages to restore.

## Validation boundary

The imported `romycore` tree is committed, but the renamed package atoms and virtual-provider resolver relationships have not yet been verified by a fresh Portage pretend/build cycle from this new repository.

The Ollama directory-inode provider patch itself was successfully built and tested against Gentoo Ollama 0.40.18 before the package was renamed. The old `allen` ebuild included the tested patch and produced a Portage binary package. The runtime lock checks on the three managed endpoints passed as described in `ZN2-OLLAMA-STATE.md`.

Do not conflate that earlier patch/build validation with a completed build test of the new `sci-ml/romy-ollama` atom or the virtual packages. Validate those package-resolution and build details before considering the overlay migration fully proven on the machine.

## v12.5 source import — committed

The complete v12.5 application source is now committed and pushed to `romy-prime/romy` on `main`.

- Commit: `9ed38a4a40b8708487acaa16c5c448bc8f4275db`
- Message: `Import Romy v12.5 application source`
- 105 files changed; 16,553 insertions and 2 deletions.
- The uploaded archive's three prebuilt executables were excluded; the Gentoo target builds binaries from source.
- The local development checkout was cloned from GitHub, imported using the guarded script, configured with the owner's Git author identity, authenticated through GitHub CLI, then committed and pushed.
- On ZN2, `go test ./...` passed and `go vet ./...` completed successfully before the commit.
- GitHub commit and repository metadata were fetched after the push, confirming the commit exists on the repository.

### Remaining import/package verification

- Confirm the source branch and local checkout remain synchronized after the push (the user-provided terminal output shows successful push to `origin/main`).
- The source-tree Ollama patch file and `romycore` patch file report the same Git blob SHA in the repository tree. A separate content fetch for SHA-256 re-verification could not be completed in this session, so do not claim that the current repository patch bytes were independently re-hashed here. The previously recorded tested patch SHA-256 remains `9e7b2db4b107a672cf0e81f3807bab6d8cd08a38eab41c827a14a1cabee65547`; retain verification of the actual patch bytes as part of packaging validation.
- The application source import milestone is complete. The complete application ebuilds (`romy-9999` and `romy-meta-9999`) remain planned work in `romycore`.


## Historical development archive import — completed

The historical archive import was run on ZN2 from `~/Downloads/import-romy-history.sh`. The script's full terminal output confirmed successful commits and pushes to both public repositories, final byte-for-byte comparisons against every Downloads original, and removal of those originals only after both pushes had succeeded.

Verified GitHub main-branch heads on 2026-12-06:

- `romy-prime/romy`: `3086787356c0caaa350803705d046d0dc8e2d1c9` — [Archive historical Romy source snapshots](https://github.com/romy-prime/romy/commit/3086787356c0caaa350803705d046d0dc8e2d1c9).
- `romy-prime/romycore`: `c4d26ce0d231f70f1dace85ffa3acf03913951a4` — [Archive historical Romycore packaging sources](https://github.com/romy-prime/romycore/commit/c4d26ce0d231f70f1dace85ffa3acf03913951a4).

### Archived in `romy`

- `archive/source-snapshots/`: 17 `romy-backend-foundation*.zip` version snapshots (base, v3–v12.5 including v11.1) and `romy-v12-shared-store-router-update.zip`.
- `archive/import-bundles/`: `romy-v12.5-source-import.tar.gz` and its original `romy-v12.5-source-import.SHA256SUMS` manifest.
- Each directory includes a README inventory and SHA-256 manifest.

### Archived in `romycore`

- `archive/overlay-snapshots/`: `ggml-allen-backend-dl-overlay.zip`, `ollama-0.40.18-allen-baseline.tar.gz`, and `romy-ollama-modelstore-lock.tar.gz`.
- `archive/provider-patches/`: seven historical patch files covering the Ollama model-store lock, Gentoo context fixes (including alternate revisions), ebuild integration, directory-inode migration locking, marker compatibility, and v12.5 validation documentation.
- Each directory includes a README inventory and SHA-256 manifest.

### Preservation and boundaries

- Archive payloads were copied without unpacking or recompression.
- Terminal output records successful byte comparisons of every archived copy against its original Downloads file before cleanup.
- Both Git pushes completed successfully before the script removed the original Downloads copies.
- The historical archives are for provenance and look-back only. They are not active build inputs and do not supersede the current application tree, current ebuilds, or current packaging documentation.
- The script's detected inventory did not include an `allen.zip` or `allen-overlay.zip`; do not claim either was archived in this run.

The three-repository migration now has the complete v12.5 application source in `romy`, the Gentoo overlay in `romycore`, and historical snapshots/patches committed to the relevant repositories. The next technical milestone is still the live `romy-9999` application ebuild and aggregate `romy-meta-9999` ebuild, followed by full Portage validation and the development-machine workflow verification.




## Gentoo target validation status — development phase

The `romycore/targets/gentoo/` record is explicitly a development/test target at this stage.

The owner confirms that there are currently no package-signing keys and no package-signing workflow configured for this environment. Builds made during this phase are experimental test artifacts; they are not being treated as normal/release packages or as a trusted binary-package distribution.

The current `/etc/portage` capture is useful as a record of the working development settings, but it is not yet the final supported/reproducibility baseline. The owner intends to complete the Romy package build in a clean Gentoo Stage 3 chroot first, then commit the validated target configuration and associated changes together as a coherent change set.

Do not add or imply package signing at this phase. Do not label current local builds as release-ready. The Stage 3 chroot result is the next validation gate for confirming the build can be reconstructed independently of the configured development workstation.

## Gentoo build-target configuration snapshot

The `romycore` repository now has a dedicated target-configuration area:

- `targets/README.md` indexes target-specific build environments.
- `targets/gentoo/README.md` reserves `targets/gentoo/` for the complete contents of the ZN2 `/etc/portage/` configuration tree.

The intent is to preserve the known-working Portage configuration used for Romy builds: `make.conf`, package USE cells, accepted keywords, package environment overrides, repository configuration, compiler flags, and other project-relevant Portage files, preserving their directory structure.

The README files are committed, but the actual ZN2 `/etc/portage` files have **not yet been copied** into the repository. The owner will populate the target directory from the development machine after pulling the new `romycore/main` commits.

Because `romycore` is public, review the captured files before committing for credentials, tokens, private URLs, passwords, signing keys, or unrelated secrets. Preserve effective build settings while keeping secret values outside Git. The target snapshot is a machine-specific reference; it is not a portable default and must not be automatically installed onto other Gentoo systems.


## Active Gentoo patch locations and ownership

The maintained patch files belong beside the ebuilds that apply them in `romycore`. The separate `archive/` tree is for historical snapshots and alternate patch revisions; it is not the active patch source.

### GGML

- Ebuilds: `sci-ml/romy-ggml/romy-ggml-1.0.0.ebuild`, `romy-ggml-1.1.1.ebuild`, and `romy-ggml-9999.ebuild`.
- Active patch file: `sci-ml/romy-ggml/files/ggml-0.28.0-llvm-23.patch`.
- The two release ebuilds include this file in `PATCHES`.
- The live `9999` ebuild checks whether the upstream CUDA MMA source still contains the old `__bf16` vector aliases and applies the compatibility patch only while that source signature remains present. This avoids blindly applying a release-specific patch to a moving upstream checkout.
- The patch addresses the LLVM 23 AMDGPU BF16 vector operand compatibility issue. The independent backend build choices and loadable-backend configuration are expressed in the ebuild's CMake arguments.

### Ollama

- Ebuild: `sci-ml/romy-ollama/romy-ollama-0.40.18.ebuild`.
- Active patches beside it:
  - `sci-ml/romy-ollama/files/ollama-0.31.1-ggml.patch`
  - `sci-ml/romy-ollama/files/ollama-0.34.2-cmake.patch`
  - `sci-ml/romy-ollama/files/100-romy-modelstore-lock.patch`
- The ebuild includes all three in its `PATCHES` array. The first two are retained compatibility/build adjustments; the third adds the directory-inode shared model-store locking implementation and its provider marker.

Historical copies and alternate revisions remain under `romycore/archive/provider-patches/`; original overlay/provider archives remain under `romycore/archive/overlay-snapshots/`. Do not replace the active package `files/` patches with archived variants without reviewing and validating the change. Ebuild source and active patch wiring in `romycore` are authoritative for Gentoo packaging.

## Complete Romy application packages planned for `romycore`

After the complete application source has been imported into `romy` and reconciled, the next packaging milestone is to make the complete Romy application installable through `romycore`. The overlay should not stop at packaging its underlying providers.

Two live packages are planned:

- **`romy-9999`** — the actual application ebuild. It should use Gentoo's Git live-source mechanism to fetch the Romy source from the authoritative GitHub repository, `https://github.com/romy-prime/romy.git`, tracking the agreed live branch (currently intended to be `main`). Portage should compile the checked-out source locally on the Gentoo machine using the machine's configured toolchain and USE configuration. This is a live source build, not a binary-distribution package and not a copied source snapshot maintained separately in the overlay.
- **`romy-meta-9999`** — the aggregate/meta package for installing the complete Romy stack from `romycore`. It should pull in the Romy application and the required companion packages so the supported integrated installation can be installed as a coherent set. Optional capabilities should remain selectable rather than being made mandatory without a dependency/feature reason.

The exact Portage category, slots, USE flags, dependency graph, optional-feature boundaries, install paths, service integration, and package split must be derived from the imported application source and its actual runtime requirements. Do not guess these from package names or from the current provider ebuilds alone. The meta package must depend on the appropriate Romy package interfaces and must not duplicate dependency ownership already handled by the application ebuild.

The Git-backed live ebuild should follow Gentoo's supported VCS live-ebuild mechanism (expected to be `git-r3`) and fetch the repository during Portage's source-fetch/unpack workflow before compilation. It should track the selected live branch rather than pinning a release tarball or a fixed commit. A new commit in GitHub becomes the source used by a subsequent live-package fetch/rebuild; `-9999` does **not** mean an already-installed binary rebuilds itself automatically whenever GitHub changes. The development/update workflow must explicitly trigger the Portage live rebuild when the source has advanced.

These two ebuilds are planned work and are **not present in the current `romycore` tree yet**. After adding them, validate the complete install through Portage: dependency resolution, USE combinations, live Git fetch, local compilation, install image, service/config/data ownership, and a clean install/test path. Only then should the complete application be considered installable from `romycore`.


### Hardware-independent and reproducible installation

The complete `romycore` installation must be reproducible across the supported Gentoo hardware range, not tailored to the current development workstation. The current machine is a development/test target, not the hardware specification for Romy.

Requirements for the application and its ebuilds:

- Build from the authoritative Romy Git source on the target machine using that machine's Gentoo toolchain and explicit Portage configuration.
- Do not hardcode the current workstation's GPU models, driver versions, device paths, storage mountpoints, model-store paths, runtime directories, endpoint ports, or locally installed backends as universal defaults.
- Keep optional accelerator/backend support selectable through appropriate USE flags and dependency declarations. A CPU-only build/install must remain a supported baseline; CUDA, ROCm/HIP, Vulkan, and other backends must be enabled only when their build requirements are selected and satisfied.
- Separate compile-time feature selection from runtime capability detection. At runtime, Romy must inspect the actual hardware, driver, and compute-runtime availability and advertise only capabilities that are usable on that installation.
- First-run setup and Settings must allow each installation to discover and configure its own storage roots, runtime locations, model storage, and optional services. Do not assume the paths or storage arrangement of the development machine.
- Keep machine-specific configuration and credentials outside the source repository and package payload. Installation should create or expose configuration defaults without overwriting existing user configuration.
- Document a supported hardware/backend matrix and validate representative configurations, including CPU-only and the supported accelerator paths. Unsupported or unavailable accelerators should not prevent a valid CPU-capable installation.

The initial portability target remains Gentoo Linux. Windows is a later separate equivalent client/application target, not a requirement to make the initial Gentoo package cross-platform.

Here, reproducible installation means that another supported machine can obtain the same authoritative source and, with its own declared toolchain, USE settings, dependencies, and local configuration, build and install the same software capability set. It does not by itself claim bit-for-bit reproducible build artifacts; that would require a separate deterministic-build policy and validation.

## Migration objective and development-machine cutover

The purpose of this repository-separation work is to make the three GitHub repositories the authoritative project sources, then switch the Gentoo development machine to work from those repositories. This is the planned workflow, not a later optional cleanup or a separate roadmap exercise.

The intended sequence is:

1. **Populate and reconcile the repositories.** Put the complete Romy application source and its software-owned documentation in `romy`; keep the Gentoo overlay and packaging in `romycore`; keep online guides and durable project recall in `romy-docs`.
2. **Build the complete application ebuilds.** After the source is present in `romy`, add `romy-9999` and `romy-meta-9999` to `romycore`. The application ebuild fetches the live source from the Romy GitHub repository and compiles it locally; the meta package provides the aggregate installation of the complete Romy stack.
3. **Validate repository contents and installability.** Confirm the source import is complete, source documentation agrees with the implementation, and the provider/virtual relationships plus the new application ebuilds resolve and build through Portage. Test the full install path and record what has and has not been validated.
4. **Prepare the development-machine cutover.** Identify the current local working trees and any local-only changes; preserve or commit needed work before changing the machine's working source. Do not overwrite or discard local changes as part of the switch.
5. **Switch the development machine to repository checkouts.** Configure the machine to pull/update from the three GitHub repositories according to their distinct responsibilities. Development then proceeds against those checkouts, with changes committed and pushed to the appropriate repository. Portage live-package rebuilds should be triggered when the tracked Git source advances; a `-9999` package does not rebuild itself automatically on every push.
6. **Verify the new workflow.** Confirm the machine is using the intended repository remotes and branches, that the working trees are clean or have explicitly understood local changes, and that normal build/test/package workflows operate from the repository checkouts.

Until those steps are complete, the local development environment and repository imports must be treated as a migration in progress. Do not describe the machine as having switched over merely because the repositories exist on GitHub.

The intended authority model after cutover is:

- `romy`: authoritative application source and software-owned documentation.
- `romycore`: authoritative Gentoo overlay and package integration.
- `romy-docs`: authoritative online documentation and durable project decisions/recall.
- Gentoo development machine: active working environment that checks out, builds, tests, and contributes changes to those repositories; it is not an independent competing source of truth.

This cutover is a controlled source-of-truth transition. Preserve local-only work, use explicit Git remotes/branches, and verify before any pull, reset, checkout, or other operation that could replace local files.
