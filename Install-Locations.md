# Install Locations

The user chooses where each app goes, and sets a default in Software's Preferences:

| Choice | Folder | Who it's for | Password |
|---|---|---|---|
| **User** | `~/Applications` | Just this user | None |
| **This computer** | `/Local/Applications` | Every user of this computer | Administrator |
| **Network** | `/Network/Applications` | Every computer that shares the folder | Administrator |

Removing an app from This computer or Network needs an administrator too; removing one from User only asks for confirmation.

## Never /System
`/System` belongs to NextBSD. Software never installs into it or changes anything under it, and it doesn't list apps NextBSD already ships in `/System/Applications`. See [[Building and Installing]] for how this works with Gershwin's components, which build into the SYSTEM domain by default.

## Authentication
The administrator steps use the settings apps' privileged helper and authentication panel ([nextbsd/nextbsd#628](https://github.com/nextbsd/nextbsd/issues/628)), like other settings changes. The helper gets a routine that only copies a built app into, or removes one from, `/Local/Applications` or `/Network/Applications`, checking every path.

Ticket: [#4](https://github.com/nextbsd/apps-software/issues/4).
