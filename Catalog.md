# Catalog

## Sources
- **Build.app's catalog:** the 104 apps Gershwin's Build.app builds from source ([Catalog.plist](https://github.com/gershwin-desktop/gershwin-components/blob/dev/Build/Resources/Catalog.plist): name, Git URL, description, make arguments). Many are third-party repositories (gcasa, anthonyc-r, probonopd, onflapp and others).
- **gershwin-components:** Gershwin's own apps, such as Processes, Console, DiskUtility, Stickies, Books and Whisper.
- **nu-gap:** the GAP apps and libraries carried forward (games, Addresses, GSPdf, Zipper, TalkSoup and more).

## Origin
Every app shows its origin after its category:
- **nu-gap** for nu-gap repositories.
- **Gershwin** for gershwin-components and Build.app's catalog.

## Not listed
- Apps NextBSD already ships in `/System/Applications`: Terminal, Workspace, InnerSpace and the settings apps (Network, Printers, Sound and the rest).
- The desktop's own parts: Menu, Dock, GWorkspace, Workspaces, TopBar, LoginPanel, window managers and the like. Users don't install these.
- Preference panes (Gershwin's Bluetooth, Display, Energy, Keyboard, Mouse, Sharing, StartupDisk, Color, GlobalShortcuts, BootEnvironments) and GNUstep's SystemPreferences: NextBSD's own settings apps cover them.
- Apps without an app icon, until their repository has one ([[App Icons]]).
- Gershwin components that copy files into `/System` themselves ([[Building and Installing]]).

## Shipped with Software
The catalog and the icons of every listed app are bundled in Software.app: the store opens instantly and offline, and nothing is downloaded at launch. Adding an app is a PR to this repository (catalog entry plus icon); users get it with the next Software package through `pkg upgrade`. The icons sit in their own folder with a credits file naming each icon's project, source and license. They belong to their projects; Software's BSD license covers its own code.

## Format
To decide in [#3](https://github.com/nextbsd/apps-software/issues/3): per app, its name, description, category, origin, source repository and path, how to build or fetch it, its icon, the libraries it needs, and its version. Where an app is in more than one source, one entry wins and the others are recorded as alternatives.

The data collected for the mockup is in [`catalog/software-data.json`](https://github.com/nextbsd/apps-software/blob/main/catalog/software-data.json).
