# Updates and Removal

- **Updates:** Software checks for newer versions (Git tags or commits, or package versions, depending on [#2](https://github.com/nextbsd/apps-software/issues/2)). The Updates view lists them with their notes and marks the ones that need an administrator. Install and Update All ask for the administrator once.
- **Removal:** an app is removed from wherever it was installed. This computer and Network need an administrator. The user's documents and preferences stay.
- **Libraries:** the libraries apps depend on (PDFKit, RSSKit, netclasses, TimeUI and others) are installed automatically when needed, into the same domain as the app, and removed only when nothing uses them.

Ticket: [#6](https://github.com/nextbsd/apps-software/issues/6).
