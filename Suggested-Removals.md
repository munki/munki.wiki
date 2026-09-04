> [!NOTE]
> This page describes a new feature planned for Munki 7.4, currently in development.

### Scenario

Perhaps you have previously made certain software available, either via managed_installs or optional_installs, that you no longer wish to support, but also do not to force its removal via managed_uninstalls. Instead, you'd like to _encourage_ (but not _require_) your users to remove the software from their machines.

Just like optional_installs is a list of software that users can choose to install (and remove), optional_uninstalls is a list of software that may only be removed. If the software is not installed, it does not appear in Managed Software Center at all. If it is installed, it appears in the Updates view in a new "Suggested removals" section, and also in the various Software views with a "Remove" button.

### manifest changes

`optional_uninstalls` is a new top-level manifest key, and is a list of strings. It's the exact same format as `managed_installs` and `optional_installs`.

### pkginfo changes

No changes to an item's pkginfo are required to support this feature, but a pkginfo must have `uninstallable` set to `true` and must have a valid and functional `uninstall_method`. You might consider changing the `description` for the item to explain that the item is no longer supported/recommended, and perhaps provide information on possible alternatives to the software. (This might be a good place to use [munki:// links](Munki-Links) to link to recommended replacements).

### UI changes

Managed Software Center showing a Suggested removal:
<img width="800" alt="MSC image 1" src="https://github.com/user-attachments/assets/db9cbb51-83b1-45b1-b450-1bd5fca179ff" />

The additional info displayed when a user clicks on the "info" icon next to "Suggested removals":
<img width="800" alt="MSC image 2" src="https://github.com/user-attachments/assets/65099cc7-ca14-459e-8662-9aa3ffcc2d33" />
