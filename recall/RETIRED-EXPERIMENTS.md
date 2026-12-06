# Retired experiments and current package scope

**Recorded:** 2026-12-06

## Retired names and projects

- **DreamzInColor** was an earlier name/software experiment and is retired. It is not a current Romy product or active package.
- **Romy-AI** and **Frag-AI** were earlier attempts that did not reach the maturity of the current Romy backend. They are historical context only, not active components or package identities.
- Do not revive these names in current repository structure, package naming, application metadata, or product documentation.

The Allen overlay archive contained stale Portage cache records for `media-gfx/dreamzincolor` and `app-misc/romy-ai`, but no corresponding ebuild source directories. Those generated cache records are not imported into `romycore`. No Frag-AI package source was present in the archive.

## Current Gentoo package scope

The current Romy-specific package identities are:

- `sci-ml/romy-ollama` — Romy-maintained Ollama provider build.
- `sci-ml/romy-ggml` — Romy-maintained GGML provider build, including its current `9999` live ebuild.
- `app-portage/setpkg` — original utility; retain its existing name and current implementation while a future Rust/C redesign is considered separately.

The archive also contains `dev-python/pyvista`, `dev-python/pyvista-validation`, and `dev-python/scooby`. These are retained as optional/legacy overlay packages for now because they were used by earlier work, but they are not part of the Ollama/GGML backend stack. Do not describe them as required by the current Romy manager unless current source or a package dependency establishes that.

Portage-generated `metadata/md5-cache` is machine-generated state, not package source. It is excluded from the overlay repository.
