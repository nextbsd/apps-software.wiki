# Building and Installing

## Source or prebuilt
Open question, [#2](https://github.com/nextbsd/apps-software/issues/2):
- **Build from source**, as Build.app does: works for every catalog entry now, but needs the developer tools and takes minutes per app.
- **Prebuilt packages:** fast and needs no compiler, but they must be built, hosted and kept current for each release.
- **Both:** prebuilt where available, building as the fallback.

## Gershwin's SYSTEM domain
gershwin-components builds into the SYSTEM domain: its top-level GNUmakefile and most components set `GNUSTEP_INSTALLATION_DOMAIN = SYSTEM`. Software builds them with the domain the user chose (`USER`, `LOCAL` or `NETWORK`) on the make command line, which overrides the makefile.

Some components copy files into `/System` themselves, so the override doesn't help. They're left out until they install by domain:
- **BootEnvironments:** its bundle into `$(GNUSTEP_SYSTEM_LIBRARY)/Bundles`.
- **Sharing:** its bundle into `$(GNUSTEP_SYSTEM_LIBRARY)/Bundles` and `sharing-helper` into `$(GNUSTEP_SYSTEM_LIBRARY)/Tools`.
- **ICNSImageRep:** itself into `/System/Library/Bundles`.

Ticket: [#5](https://github.com/nextbsd/apps-software/issues/5).
