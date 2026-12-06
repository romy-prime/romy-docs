# Gentoo provider, virtual, and eselect pattern

**Recorded:** 2026-12-06

The agreed packaging design uses Gentoo's modern virtual-package model rather than old-style `PROVIDE`.

## Wine is the reference for two separate layers

Gentoo's `virtual/wine` is a dependency contract. Its `RDEPEND` uses an OR dependency across the supported `app-emulation/wine-*` implementations, and passes the relevant USE requirements to those providers. Consumers depend on `virtual/wine` instead of hard-coding a particular Wine implementation.

Gentoo's `app-eselect/eselect-wine` is a separate selector. It manages which installed Wine variant is active in the system's command and library paths. The virtual and the selector solve different problems:
- the virtual selects/provides a package capability for dependency resolution;
- the eselect module selects the active installed implementation at runtime.

Do not conflate a virtual package with an eselect module, and do not use obsolete `PROVIDE` metadata.

## Repository management is a third, separate concern

Gentoo's `app-eselect/eselect-repository` manages alternate ebuild repositories through `/etc/portage/repos.conf`. The standard module can add, enable, disable, remove, and create overlays. Romy should document the standard `eselect repository` workflow for `romycore`; a custom eselect module is not needed merely to manage this overlay.

## Romy package naming and provider intent

Romy-maintained custom implementations have distinct package atoms:
- `sci-ml/romy-ggml` is the Romy-maintained GGML provider. Upstream project/source naming remains `ggml`; source URLs and distfile names should not be changed to `romy-ggml`.
- `sci-ml/romy-ollama` is the Romy-maintained Ollama provider. Upstream project/source naming remains `ollama`; the installed executable remains `/usr/bin/ollama`, with existing Ollama service/init names and runtime identity retained.

The corresponding virtual packages should express the supported provider choices, for example `virtual/ggml` and `virtual/ollama`, and Romy-maintained consumers should depend on the virtual contract where provider substitution is intended. Providers that install colliding files must not be co-installed; blocker and slot/subslot design must match the actual installed interfaces.

GGML is a shared-library provider with a meaningful subslot. Preserve the package's ABI rebuild contract when designing `virtual/ggml`; do not casually flatten its subslot to a constant virtual slot. Use versioned virtual ebuilds when needed to map each provider ABI subslot, following Gentoo's documented virtual/subslot model.

## Live GGML ebuild

The `9999` GGML ebuild represents the current live source checkout and is intentionally retained. It is not stale merely because versioned release ebuilds also exist. Its source checkout still comes from the upstream `ggml` project; the custom package atom is `romy-ggml`.

## setpkg

`app-portage/setpkg` is an original Romy/Allen utility, not a renamed upstream package. Keep its existing package name and current source files intact during this repository import. Known errors and a possible stronger implementation in Rust or C are future redesign work, not a reason to rewrite or discard the existing utility during the import.
