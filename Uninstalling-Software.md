This page is under development and is a work-in-progress.

## Introduction

Munki supports several methods of uninstalling software. In many cases, it will propose a reasonable method based on the installer_type of an item. But just as you, the admin, should test that installation via Munki works before adding an item to a manifest, if you intend also to support uninstallation of an item, you should test that as well.

## Relevant pkginfo keys
- [`uninstallable`](#uninstallable)
- [`uninstall_method`](#uninstall_method)
- [`uninstall_script`](#uninstall_script)
- `preuninstall_script`
- `postuninstall_script`
- `uninstallcheck_script`
- `preuninstall_alert`
- `unattended_uninstall`

### `uninstallable`
The value for this key is boolean. Set it to `false` if the software cannot be removed, you do not want to be removed via Munki, or you have no reliable method for removing the software. If you set the value to `true`, there must be a functional `uninstall_method`. If this key is missing, the value defaults to `false`.

### `uninstall_method`
The value for this key is a string. The supported values are:
- [`removepackages`](#removepackages)
- [`remove_copied_items`](#remove_copied_items)
- `uninstall_script`(#uninstall_script)
- `uninstall_package`
- The absolute path to a locally-installed script or executable (not recommended; use `uninstall_script` instead)

#### `removepackages`
An `uninstall_method` of `removepackages` attempts to perform an uninstall by using data from installed package receipts to determine a list of files installed by the item to be removed (and not by any other package) and remove those. This method is typically used with items installed via Apple Installer packages. In order to work:
1) The pkginfo must contain a `receipts` array listing the package identifiers for the component packages that are installed
2) The local receipts database on the local machine must contain entries for those package identifiers
If these conditions are met, `managedsoftwareupdate` can compile a list of files to remove and attempt to remove them, and thus uninstall the software.  

The `removepackages` uninstall method can fail to have the expected results if the installer package installs files not present in the package payload; for example if it does significant installation work in a package preinstall or postinstall script. A primary example would be packages for Adobe products created via tha Adobe Admin Console. Such packages don't actually make use of the traditional Apple package payload, but instead serve as a wrapper for several proprietary Adobe installation tools. 

#### `remove_copied_items`
This uninstall method is typically used with `copy_from_dmg` installer_types. It simply uses the `items_to_copy` array in the pkginfo to determine what was copied from the disk image to the local disk, and then removes those items.

#### `uninstall_script`
This is the most flexible uninstall method, but also the most complex to implement: _you_ provide a script to perform the uninstall. If you use this, the `uninstall_method` must be "uninstall_script" _and_ there must be an `uninstall_script` key in the pkginfo. The (string) value for that key is a script that will be run to perform the uninstall.
```xml
<key>uninstallable</key>
<true/>
<key>uninstall_method</key>
<string>uninstall_script</string>
<key>uninstall_script</key>
<string>#!/bin/sh
/bin/rm -r /Applications/Foo.app
/bin/rm -f /Library/Application\ Support/Foo
</string>
```
