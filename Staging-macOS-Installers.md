### Introduction

Munki 6 adds support for a new feature to assist in upgrading macOS. This feature copies an "Install macOS" application to /Applications, then notifies the user the upgrade is available in Managed Software Center. When the user clicks "Update", the "Install macOS" application is launched for the user, and admin rights are temporarily added to the user account if needed.

### Other macOS upgrade strategies

Munki 3 added support for Apple's `startosinstall` tool to initiate macOS upgrades. This is still supported in Munki 6, but as with Munki 5, it currently works only on Intel Macs. Learn more [here](macOS Installer Application support).

### munkiimport changes

Since an admin could import a macOS installer with the intention of creating a `startosinstall` item or a `stage_os_installer` item, `munkiimport` now has an `--installer-type` option, which is currently supported _only_ for use with macOS installers, and can take a value of one of "startosinstall", "stage_os_installer", or "copy_from_dmg" (the latter would create a pkginfo item that resulted in the "Install macOS" app being copied into /Applications just as it would with, say, Firefox, or Chrome).

### Creating a "stage_os_installer" item

Use `munkiimport --installer-type stage_os_installer <path/to/dmg/containing/Install\ macOS\ Foo.app` to generate a pkginfo supporting this new install mechanism. Optionally use --arch arm64 to limit this to Apple silicon.

### Supporting Intel Macs and Apple silicon Macs

You could use a `stage_os_installer` item on both Intel and Apple silicon, or you could use `supported_architectures` to have two items, both named "InstallVentura" -- one for Intel that uses `startosinstall`, and one for Apple silicon that uses `stage_os_installer`

### Additional info

I recommend setting "unattended_install" to _True_ for a `stage_os_installer` item. This will cause Munki to do the staging in the background without necessarily requiring user interaction. The actual launch of the Install macOS application will still always only happen interactively (meaning the user must explicitly initiate the install).

There are two "phases" to a `stage_os_installer` installation flow:
  - Download the disk image and copy the app to /Applications (this is nearly identical to the existing copy_from_dmg installer type)
  - Notify the user of a staged OS installer and launch it for the user, temporarily adding admin rights if needed.

It's better that the display name and description displayed in Managed Software Center be different for the two phases, and `munkiimport` will help you with that. In addition to the the `display_name` and `description` fields, the pkginfo for `stage_os_installer` items can contain two new fields: `display_name_staged` and `description_staged`. These "take over" for the display_name and description once the item is staged and ready to be launched.

```xml
	<key>description</key>
	<string>Downloads installer for macOS version 13.0 Build 22A5321d</string>
	<key>description_staged</key>
	<string>Installs macOS version 13.0 Build 22A5321d</string>
	<key>display_name</key>
	<string>macOS Ventura beta installer</string>
	<key>display_name_staged</key>
	<string>Install macOS Ventura beta</string>
```
