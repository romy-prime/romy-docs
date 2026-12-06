# Python / PyVista pipeline support packages

**Source:** `allen.zip`  
**Observed source date:** 2026-12-06  
**Purpose:** Preserve locally maintained Gentoo ebuilds used by the Python/PyVista pipeline.

## Packages present as actual overlay content

The uploaded `allen.zip` contains complete ebuild source and package metadata for:

| Atom | Version in archive | Role described by its ebuild |
|---|---:|---|
| `dev-python/scooby` | 0.10.0 | Pretty printer for Python environment and system information |
| `dev-python/pyvista` | 0.49.3 | 3D plotting and mesh analysis through VTK |
| `dev-python/pyvista-validation` | 0.5.0 | Validate and standardize array-like input for PyVista |

The archive includes their ebuilds and Manifests; PyVista also has `metadata.xml`.

A check of the Gentoo repository tree on 2026-12-06 found no corresponding upstream package directories for these three atoms. Retain them as locally maintained packages in `romycore`; do not remove them on the assumption that Gentoo provides them.

Their future use is not yet decided. Romy's manager now handles model lifecycle and related orchestration, so some of the earlier Python pipeline support may no longer be needed in the same way. Keep the ebuilds available in the overlay without implying that every package is a required runtime dependency or must be installed by default.

## Historical experiments represented only by cache records

The archive contains Portage md5-cache records for the following names, but no corresponding actual ebuilds, Manifests, or support files:

- `media-gfx/dreamzincolor` — an earlier name/software experiment that has since been abandoned.
- `app-misc/romy-ai` — an earlier attempt at the project, superseded by the present backend work.
- `frag-ai` — another earlier attempt, which did not approach the maturity of the current Romy backend.

These are historical project context only. They are not active packages, missing ebuilds to recover, or candidates for import into the current overlay. The current Romy backend has progressed substantially beyond those earlier experiments.

## Import rule

Keep the actual Python support ebuilds and their package files in `romycore`. Do not fold these pipeline dependencies into the Romy Go application repository merely because they support Romy workflows. Record their relationship to the pipeline in documentation, while keeping the package definitions in the Gentoo overlay.
