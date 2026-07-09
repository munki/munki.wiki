### Introduction

A core feature of Munki is keeping software up-to-date. Every time it runs, it compares the versions it has on the server against the versions installed on the local machine and updates any software at a lower version than it has on the server.

Munki's default behavior when an item on the local machine has a _higher_ version than that on the server is to leave it alone. This is great when you have users that for whatever reason need to test newer versions (or perhaps they are actually _developing_ the newer version of the software), or some other process like a vendor auto-updater updates an item before you get the new version into Munki.

But occasionally you may have a need to downgrade an item. Perhaps a new version has issues and you need to downgrade until the vendor fixes them in a newer release.

Munki doesn't have a built-in mechanism to downgrade software. Apple's installer (and installer packages) do not natively support that functionality (and in some ways, described later, actively fight _against_ it). Installing an older version of a package over a newer install may or may not result in the desired outcome.

But it is possible to downgrade software using Munki. Note that this is not, strictly speaking, "downgrading". It's really _forcing a specific version_. Machines with a lower version will be upgraded to this version; machines with a newer version will be downgraded to this version.

### Creative use of the installs array

See [How Munki Decides What Needs To Be Installed](How-Munki-Decides-What-Needs-To-Be-Installed) to see how Munki decides if a given item needs to be installed (or not). Most of the mechanisms involve comparing versions of receipts or bundles or plists, but there are a couple of mechanisms that don’t rely on version comparisons.

If an item in an [installs array](Pkginfo-Files#installs-array) is a [file](Pkginfo-Files#installs-array-item-file) (instead of an application, bundle, or plist), Munki has no version information to work with. It uses either the mere existence of the file, or, if available, compares md5checksums to verify the file contents are the same.

This will be useful for this task, because instead of Munki being able to tell that an older version is installed and therefore it needs to be updated, it can only tell that the wrong version is installed and therefore the “right” version needs to be installed.

In order to make use of this, you’ll need to find a file (or files) that consistently changes for every single release of the software (or at least a file that can be used to accurately identify the desired version of the software). For application bundles, a good candidate for this file is usually the binary executable located in the Contents/MacOS directory inside the application bundle.

You can generate the appropriate installs array with `makepkginfo -f /Applications/Foo.app/Contents/MacOS/Foo`, which will output something that looks like this:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>catalogs</key>
	<array>
		<string>testing</string>
	</array>
	<key>installs</key>
	<array>
		<dict>
			<key>md5checksum</key>
			<string>17b6c16d40746e110287381616e6c02b</string>
			<key>path</key>
			<string>/Applications/Foo.app/Contents/MacOS/Foo</string>
			<key>type</key>
			<string>file</string>
		</dict>
	</array>
</dict>
</plist>
```

You'd then copy the installs array into the pkginfo for the version you want to downgrade to, possibly replacing the existing `installs` array.

### Blocking applications

If the item you are modifying to support downgrading had an `installs` array containing one or more application entries, you'll probably want to add those applications to the `blocking_applications` array, creating one if needed. Munki will use any applications in an `installs` array as "virtual" blocking_applications if there is no `blocking_applications` array. If your modifications remove those application entries from the `installs` array, you'll need to explicitly add them to `blocking_applications` if you want Munki to avoid updating an application that is in use.

### Catalog considerations

Next, you'd make sure that this version is the highest/latest version available in one or more catalogs. If you want to downgrade everyone, perhaps that means making sure this is the latest version available in the "production" catalog. If you are intending to downgrade only some clients, you might need to create a new catalog, and assign that new catalog to some subset of manifests.

### Problem solved...

When Munki processes this item for install, since it has no version information to use for comparison, it can only see  if the currently-installed software has the same checksum for the `installs` file (or not). If the checksums do not match, Munki will decide it needs to install this item.

### One more thing

If the installer item is a `copy_from_dmg` style item, you probably will be successful with just the new `installs` array. If, however, the installation uses an Apple package (and the `installer_type` is not defined in the pkginfo), you will probably run into an under-documented feature of Apple's installer that you must work around.

By default, Apple's installer will refuse to downgrade application bundles. It will seem to install the package, but the installed application bundle will remain unchanged. You can see some indication of this behavior in the installer log at `/var/log/install.log`, where you might see lines like this:

```
Mar 14 14:44:08 hostname installer[61528]: PackageKit: Skipping component "org.bar.foo" (59.0.0) because the version 60.0.0 is already installed at /Applications/Foo.app.
```

An easy way to side-step this behavior is to _remove_ the application bundle before the installer attempts to install the package; you can do this in a pkginfo `preinstall_script`:

```xml
<key>preinstall_script</key>
<string>#!/bin/sh
/bin/rm -rf /Applications/Foo.app
exit 0
</string>
```

If the newer version of the application is not present on-disk when Apple's installer attempts to install the older package, there will be no newer component to trigger this behavior.

### See also

https://managingosx.wordpress.com/2018/03/15/using-munki-to-revert-or-downgrade-software/



