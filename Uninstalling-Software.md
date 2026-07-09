## Introduction

Munki supports several methods of uninstalling software. When creating a pkginfo with `makepkginfo`, or importing an item with `munkiimport`, in many cases it will propose a reasonable uninstall method based on the `installer_type` of an item. But just as you, the admin, should test that installation via Munki works before adding an item to a manifest, if you intend also to support uninstallation of an item, you should test that as well. This is especially important for items you add to `optional_installs`.

## Relevant pkginfo keys
- [`uninstallable`](#uninstallable)
- [`uninstall_method`](#uninstall_method)
- [`uninstall_script`](#uninstall_script)
- [`preuninstall_script`](#preuninstall_script)
- [`postuninstall_script`](#postuninstall_script)
- [`uninstallcheck_script`](#uninstallcheck_script)
- [`preuninstall_alert`](#preuninstall_alert)
- [`unattended_uninstall`](#unattended_uninstall)
- [`uninstaller_item_location`](#uninstaller_item_location)

### uninstallable
The value for this key is boolean. Set it to `false` if the software cannot be removed, you do not want to be removed via Munki, or you have no reliable method for removing the software. If you set the value to `true`, there must be a functional `uninstall_method`. If this key is missing, the value defaults to `false`.

### uninstall_method
The value for this key is a string. The supported values are:
- [`removepackages`](#removepackages)
- [`remove_copied_items`](#remove_copied_items)
- [`uninstall_script`](#uninstall_script)
- [`uninstall_package`](#uninstall_package)
- The absolute path to a locally-installed script or executable (not recommended; use `uninstall_script` instead)

#### removepackages
An `uninstall_method` of `removepackages` attempts to perform an uninstall by using data from installed package receipts to determine a list of files installed by the item to be removed (and not by any other package) and remove those. This method is typically used with items installed via Apple Installer packages. In order to work:
1) The pkginfo must contain a `receipts` array listing the package identifiers for the component packages that are installed
2) The local receipts database on the local machine must contain entries for those package identifiers  

If these conditions are met, `managedsoftwareupdate` can compile a list of files to remove and attempt to remove them, and thus uninstall the software.  

The `removepackages` uninstall method can fail to have the expected results if the installer package installs files not present in the package payload; for example if it does significant installation work in a package preinstall or postinstall script. A primary example would be packages for Adobe products created via the Adobe Admin Console. Such packages don't actually make use of the traditional Apple package payload, but instead serve as a wrapper for several proprietary Adobe installation tools. 

#### remove_copied_items
This uninstall method is typically used with `copy_from_dmg` installer_types. It simply uses the `items_to_copy` array in the pkginfo to determine what was copied from the disk image to the local disk, and then removes those items.

#### uninstall_script
This is the most flexible uninstall method, but also the most complex to implement: _you_ provide a script to perform the uninstall. If you use this, the `uninstall_method` must be "uninstall_script" _and_ there must be an `uninstall_script` key in the pkginfo. The (string) value for that key is a script that will be run to perform the uninstall.

This script could simply do a set of `rm -r`s to remove files, or it could execute a vendor-supplied tool that performs the uninstall.
```xml
	<key>uninstall_method</key>
	<string>uninstall_script</string>
	<key>uninstall_script</key>
	<string>#!/bin/bash
"/Applications/Utilities/Adobe Creative Cloud/Utils/Creative Cloud Uninstaller.app/Contents/MacOS/Creative Cloud Uninstaller" -u
</string>
	<key>uninstallable</key>
	<true/>
```
If the script returns a non-zero exit code, the attempted uninstall will report as failed, though the next install check may or may not consider the item still installed.

#### uninstall_package
Use this method if the vendor provides an Apple installer package to uninstall the software. The key `uninstaller_item_location` contains the repo path to the uninstaller pkg. This can be provided to `makepkginfo` or `munkiimport` using the `--uninstalleritem` option.

### preuninstall_script
The (string) value for this key is a script to be run _before_ the main uninstall_method. This can be used to run some code before performing a `removepackages` or `remove_copied_items` uninstall -- perhaps to quit certain processes before starting the uninstall.

Failure (non-zero exit code) of the `preuninstall_script` will abort the removal attempt.

```xml
<key>preuninstall_script</key>
<string>#!/bin/sh
/usr/bin/killall SomeSpecificProcessName
</string>
```

### postuninstall_script
The (string) value for this key is a script to be run _after_ the main uninstall_method. This can be used to run some code after performing a `removepackages` or `remove_copied_items` uninstall -- perhaps to do some additional cleanup or removing items the main uninstall method misses (perhaps because the items aren't part of the install "payload").

Failure (non-zero exit code) of the `postuninstall_script` will log errors, but the removal will be considered complete.

```xml
<key>postuninstall_script</key>
<string>#!/bin/sh
/bin/rm -r /Users/Shared/SomeToolDocumentation
</string>
```

### uninstallcheck_script
The (string) value for this key is a script to be run to determine if the item needs to be uninstalled. An exit code of 0 means uninstall is needed; any other return code causes uninstall to be skipped. This can be used if the `receipts` array and/or `installs` array is not present or isn't useful for determining if an item is present and needs to be uninstalled.

### preuninstall_alert
This dictionary specifies an alert dialog to be shown to the user before an attempted uninstall. [More info](Pkginfo-Files#preinstall_alert--preuninstall_alert--preupgrade_alert)
```xml
<key>preuninstall_alert</key> 
<dict>
    <key>alert_title</key>
    <string>Important Information</string>
    <key>alert_detail</key>
    <string>If you remove this software, you won't be able to do this important thing!</string>
    <key>ok_label</key>
    <string>OK</string>
    <key>cancel_label</key>
    <string>Cancel</string>
</dict>
```

### unattended_uninstall
The value for this key is boolean. Set it to `true` if you'd like Munki to attempt to do removals without notifying the user. [More info](Pkginfo-Files#unattended-installs-and-uninstalls)

### uninstaller_item_location
The value for this key is a string that specifies the (repo pkg directory) relative path to an Apple installer package that when installed, performs an uninstall. [More info](#uninstall_package)