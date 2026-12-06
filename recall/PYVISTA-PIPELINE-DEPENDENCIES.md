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

A check of the current Gentoo repository tree on 2026-12-06 found no corresponding upstream package directories for these three atoms. Retain them as locally maintained packages in `romycore`; do not remove them on the assumption that Gentoo provides them.

## Other observed cache entries

The archive also contains Portage md5-cache records for:

- `media-gfx/dreamzincolor-0.1.0`
- `app-misc/romy-ai-1.0.0`

However, the archive contains no corresponding package directories, ebuilds, Manifests, or supporting files for those two atoms. These are cache-only remnants in this archive, not importable package sources. Recover their original ebuilds from another source before adding them to the repository.

## Import rule

Keep the actual Python support ebuilds and their package files in `romycore`. Do not fold these pipeline dependencies into the Romy Go application repository merely because they support Romy workflows. Record their relationship to the pipeline in documentation, while keeping the package definitions in the Gentoo overlay.
