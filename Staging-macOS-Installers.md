### Introduction

Munki 6 adds support for a new feature to assist in upgrading macOS. This feature copies an "Install macOS" application to /Applications, then notifies the user the upgrade is available in Managed Software Center. When the user clicks "Update", the "Install macOS" application is launched for the user, and admin rights are temporarily added to the user account if needed.

### Other macOS upgrade strategies

Munki 3 added support for Apple's `startosinstall` tool to initiate macOS upgrades. This is still supported in Munki 6, but as with Munki 5, it currently works only on Intel Macs. Learn more [here](macOS Installer Application support).

### munkiimport changes

Since an admin could import a macOS installer with the intention of creating a `startosinstall` item or a `stage_os_installer` item, `munkiimport` now has an `--installer-type` option, which is currently supported _only_ for use with macOS installers, and can take a value of one of "startosinstall", "stage_os_installer", or "copy_from_dmg" (the latter would create a pkginfo item that resulted in the "Install macOS" app being copied into /Applications just as it would with, say, Firefox, or Chrome).
