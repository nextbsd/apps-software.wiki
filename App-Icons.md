# App Icons

Every app in Software has its own app icon, taken from its repository and shown everywhere the app appears. An app without one isn't listed until it has one.

Icons were found through each repository's GNUmakefile (`*_APPLICATION_ICON`), then its Info plist, then a file named after the app. [`catalog/icon-sources.json`](https://github.com/nextbsd/apps-software/blob/main/catalog/icon-sources.json) records where each came from, or why none was found.

The apps still missing one are listed in [#7](https://github.com/nextbsd/apps-software/issues/7).
