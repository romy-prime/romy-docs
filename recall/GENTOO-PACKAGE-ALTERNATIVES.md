# Gentoo package alternatives and eselect patterns

**Recorded:** 2026-12-06  
**Purpose:** Preserve the Gentoo examples the project owner supplied as design references for Romy package identity, provider interfaces, variant selection, and repository management.

## Wine: virtual provider interface plus active-variant selection

The Gentoo Wine packaging demonstrates two related but distinct mechanisms:

1. `virtual/wine` is the dependency interface. Its current EAPI 8 ebuild uses an OR dependency across the available providers:
   - `app-emulation/wine-vanilla`
   - `app-emulation/wine-staging`
   - `app-emulation/wine-proton`

   It also forwards the ABI-related USE requirements to those providers. Consumers that only need Wine can depend on `virtual/wine` instead of binding themselves to one implementation.

2. `app-eselect/eselect-wine` manages which installed Wine slot/variant is active. It installs the `wine.eselect` module, maintains its selection state under `/etc/eselect/wine`, and exposes the selected commands through the configured environment.

This is the relevant design reference when a dependency should name a capability while the actual implementation package has its own distinct atom, and when multiple installed implementations need an explicit active selection.

References:
- Gentoo `virtual/wine` ebuild: https://github.com/gentoo/gentoo/blob/master/virtual/wine/wine-0-r11.ebuild
- Gentoo `eselect-wine` ebuild: https://github.com/gentoo/gentoo/blob/master/app-eselect/eselect-wine/eselect-wine-2.0.2-r2.ebuild
- Wine project page: https://wiki.gentoo.org/wiki/Project:Wine

## eselect-repository: repository configuration management

`app-eselect/eselect-repository` is a separate example of an eselect module managing a system-wide choice/configuration domain. It manages Portage repository entries in `/etc/portage/repos.conf`, including listing, enabling, disabling, adding, and removing repositories. It supersedes layman for the repository-management operations supported by Portage.

This is **not** a package virtual and is not the provider interface for a package capability. It is the reference for managing repository configuration through an eselect module.

References:
- Project source: https://github.com/gentoo/eselect-repository
- Gentoo usage documentation: https://wiki.gentoo.org/wiki/Eselect/Repository

## Application to Romy packaging

- Keep Romy-maintained implementation packages under their distinct `romy-` atoms, such as `sci-ml/romy-ggml` and `sci-ml/romy-ollama`.
- Use virtual package atoms as dependency interfaces for capabilities that consumers should depend on independently of the concrete provider. The virtual ebuild should express the permitted provider set in `RDEPEND`; do not attempt to emulate a modern virtual with the old `PROVIDE` mechanism.
- Where more than one implementation can be installed and the user must choose which one is active, consider a dedicated eselect module, following the Wine model. Do not add such a selector merely because the package is custom-named; it is only useful when there is a real active-variant choice to manage.
- Repository enablement and synchronization are separate from package-provider selection. Romy's `romycore` overlay should be configured as a Portage repository (for example through `eselect repository`), while its virtual packages provide dependency-level capability names.

## Gentoo virtuals reference

Gentoo's development guide describes modern virtuals as regular packages in the `virtual` category that install no files and express their providers in dependency strings. The old `PROVIDE`-style virtuals are not accepted in the Gentoo repository.

Reference: https://devmanual.gentoo.org/general-concepts/virtuals/index.html
