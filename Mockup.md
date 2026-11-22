# Mockup

[`mockups/software.html`](https://github.com/nextbsd/apps-software/blob/main/mockups/software.html) is an interactive prototype of Software in the NextBSD theme. Download it and open it in a browser; it's one file with the app icons built in.

It shows:
- **Featured:** a featured app, New & Noteworthy, Top Charts, Games and categories.
- **Browsing:** categories, All Apps, and search; a sortable list with a detail pane.
- **Details:** icon, description, category and origin, source repository, version, size, where the icon came from, and the libraries the app needs.
- **Installing:** Install with an "Install for:" pop-up (User, This computer, Network). The last two show an authentication sheet.
- **Installed:** each app's location, with Open and Uninstall.
- **Updates:** selectable updates with notes; locations that need an administrator are marked.
- **Preferences** (Software menu or ⌘,): the default install location.

Ratings, download counts, sizes, versions and update notes are made up, categories are guesses, and authentication is simulated (any password works). What you install in it is remembered in the browser.

Building the real app from it is [#8](https://github.com/nextbsd/apps-software/issues/8).
