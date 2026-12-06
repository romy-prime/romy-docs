# Romy project documentation

This repository contains the **online project documentation** for Romy. It supplements the documentation shipped with the software; it does not replace it.

## Repository boundaries

- [romy](https://github.com/romy-prime/romy) contains the application source. Its in-tree `docs/`, man pages, README files, examples, and other documentation remain part of the software.
- [romycore](https://github.com/romy-prime/romycore) contains the Gentoo overlay, ebuilds, patches, profiles, and packaging metadata.
- This repository contains online project guides and durable project recall.

## Repository layout

- `docs/` — online project guides, reference material, architecture explanations, and operational guides.
- `recall/` — durable project facts, decisions, validated behavior, and continuity notes.

Recall files are maintenance references, not substitutes for source code, API contracts, in-tree documentation, or current system inspection. Operational facts should carry validation context and be refreshed when implementation or machine configuration changes.

No documentation-site generator or deployment mechanism is assumed yet.
