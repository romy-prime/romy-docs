# Romy project baseline

**Baseline date:** 2026-12-06  
**Application version represented by the source archive:** v12.5

## Repository responsibilities

- `romy-prime/romy` is the application source repository. Documentation shipped with the software stays in this repository, including its in-tree `docs/`, command documentation, examples, and API contracts.
- `romy-prime/romycore` is the Gentoo overlay repository. It should be a Portage overlay that inherits from Gentoo rather than copying the full Gentoo tree.
- `romy-prime/romy-docs` is the online project documentation repository. It supplements, and does not supplant, documentation shipped with the software.
- The `recall/` directory in this repository stores durable project context and validated operational facts.

## Naming and packaging decisions

- Romy-maintained custom Gentoo packages use a `romy-` package-name prefix to distinguish them from upstream packages.
- A custom package name should not gratuitously rename the executable or service interface it installs. For example, the intended custom Ollama package atom is distinct from the upstream package, while the installed executable remains `/usr/bin/ollama`.
- The planned Gentoo repository uses `masters = gentoo`; it should contain Romy-maintained packages and overlay metadata, not a duplicate Gentoo tree.
- The application and Gentoo overlay are separate repositories. Do not combine them into a monorepo.

## Runtime architecture

- Romy Core is the central coordinator for provider lifecycle and shared-store operations.
- The runtime manager launches and supervises registered provider processes directly. Managed Ollama providers are Core child processes; they are not separate provider systemd services.
- The system service identity is `romycore:romycore`. The systemd unit is `romy.service`.
- Managed and external providers are distinct lifecycle categories. An external endpoint must not be adopted or managed merely because it is reachable.

## Source and installed documentation

The application repository remains the source for software behavior and the documentation needed alongside the installed software. This repository provides online project material and continuity notes; it must not become a runtime dependency.
