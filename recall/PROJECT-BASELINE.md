# Romy project baseline

**Baseline date:** 2026-12-06  
**Application source baseline:** v12.5  
**Gentoo overlay import:** committed to `romy-prime/romycore` on `main`

## Repository responsibilities

- [`romy-prime/romy`](https://github.com/romy-prime/romy) is the application source repository. The software's own `docs/`, man pages, command documentation, API schema, examples, changelogs, and install-time documentation remain in this repository.
- [`romy-prime/romycore`](https://github.com/romy-prime/romycore) is the Gentoo overlay: ebuilds, Manifests, patches, profiles, and Portage repository metadata. It inherits from Gentoo; it is not a clone of the Gentoo tree.
- [`romy-prime/romy-docs`](https://github.com/romy-prime/romy-docs) is the online project documentation and durable project recall repository. It supplements, and does not replace, the documentation shipped with the software.
- The `recall/` directory in this repository preserves project decisions, machine-specific facts, validated behavior, and continuity notes. It is not a runtime dependency.

Do not merge these three repositories into a monorepo. Keep software documentation with the software even when online guides describe the same subsystem.

## Romy product component names

- **RomyCore** is the local system application: the system-services stack, manager and controller, with a native system interface.
- **Romy-Face** is the browser interface.
- **Romy-Know**, **Romy-Think**, **Romy-Learn** and **Romy-Speak** are distinct Romy components.
- Product component names are not repository names. In particular, the `romycore` GitHub repository is the Gentoo overlay; it is not the product definition of RomyCore.
- The existing Go Core service and native Qt interface are implementation layers within the RomyCore system application. Keep their actual implementation/validation status separate from the product architecture.

## Gentoo package identity and provider contracts

- Romy-maintained replacements/specializations use a distinct `romy-` package-name prefix where an upstream package of the same name exists.
- The custom GGML package atom is `sci-ml/romy-ggml`; the custom Ollama package atom is `sci-ml/romy-ollama`.
- The upstream project/source names remain `ggml` and `ollama`. Preserve source archive names, upstream project paths, shared-library names, executable paths, service names, and runtime account names where required for compatibility.
- The installed Ollama executable remains `/usr/bin/ollama`; its init/systemd service naming and `ollama` runtime identity also remain unchanged.
- Use new-style virtuals as dependency interfaces where consumers should accept either provider: `virtual/ggml` and `virtual/ollama`. The virtual ebuilds express provider alternatives and, for GGML release versions, match the relevant ABI subslot and forward backend/CPU USE requirements.
- Do not use the legacy `PROVIDE` mechanism to imitate modern virtuals. The Gentoo Wine pattern is the reference: the virtual is the dependency-level provider contract; the concrete implementations retain their own atoms.
- `eselect-wine` is an additional example for choosing among installed Wine variants, not the same thing as the virtual. No Romy-specific eselect provider selector is currently required. Add one only if there is a real installed-variant selection interface to manage.
- `eselect-repository` is for managing Portage repository configuration, not package providers. Use the normal Gentoo repository mechanism for enabling `romycore`.

## Original utility and retained Python support

- `app-portage/setpkg` is the original local utility. Keep its atom/name as `setpkg`; it is not a repackage of an upstream project and does not need a `romy-` prefix.
- The current `setpkg` implementation has known issues reported by the owner. Preserve it as-is for now. A stronger redesign, potentially in Rust or C, is future work and must not be mixed into this overlay import.
- Retain `dev-python/scooby`, `dev-python/pyvista`, and `dev-python/pyvista-validation` in the overlay. Their future role in the pipeline is undecided; their presence does not mean all three are mandatory runtime dependencies or should be installed by default.
- `dreamzincolor`, `romy-ai`, and `frag-ai` are historical attempts/experiments, not current package imports. In `allen.zip`, DreamzInColor and romy-ai appeared only as old Portage cache records, without ebuild source. Frag-AI was another earlier attempt described by the owner. Do not recreate these as active packages.

## Runtime architecture

- RomyCore is the local system application and central manager/controller. Its system-services stack includes the Go Core service that coordinates provider lifecycle, model-management operations, and shared-store coordination.
- The runtime manager launches and supervises registered provider processes directly. Managed Ollama providers are Core child processes, not separately managed provider systemd services.
- System runtime identity is `romycore:romycore` (UID 996); the systemd unit is `romy.service`.
- Managed and external providers are distinct lifecycle categories. An external endpoint must not be adopted into Core management just because it is reachable.
- The current provider-neutral model lifecycle contract has Ollama as its implemented provider adapter; do not imply that other provider adapters are complete.

## Gentoo repository configuration

- `romycore` identifies itself through `profiles/repo_name`.
- `metadata/layout.conf` declares `masters = gentoo` and `auto-sync = false`.
- Generated `metadata/md5-cache`, distfiles, and package binary directories are not source content for the repository.
- The repository can be configured through Gentoo's `eselect repository` facilities. Romy does not need to replace that tool.

## Source and installed documentation

The application repository remains authoritative for software behavior and the documentation needed alongside installed software. This repository provides online project material and durable recall; it must not become a runtime dependency.
