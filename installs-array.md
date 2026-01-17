pkginfo items can contain an `installs` array. An example:

```xml
<key>installs</key>
<array>
	<dict>
		<key>CFBundleIdentifier</key>
		<string>org.mozilla.firefox</string>
		<key>CFBundleName</key>
		<string>Firefox</string>
		<key>CFBundleShortVersionString</key>
		<string>147.0</string>
		<key>CFBundleVersion</key>
		<string>14726.1.5</string>
		<key>minosversion</key>
		<string>10.15.0</string>
		<key>path</key>
		<string>/Applications/Firefox.app</string>
		<key>type</key>
		<string>application</string>
		<key>version_comparison_key</key>
		<string>CFBundleShortVersionString</string>
	</dict>
</array>
```

The `installs` array provides a way for Munki to determine if a given item is installed or needs to be updated. Munki uses the `installs` array to check for the existence (and often version) of each item listed. If an item is missing or has an older version, Munki chooses to install or update the software.

`installs` arrays can contain several different item types

#### application type

```xml
<dict>
    <key>type</key>
    <string>application</string>
    <key>path</key>
    <string>/Applications/Server/Workgroup Manager.app</string>
    <key>CFBundleName</key>
    <string>Workgroup Manager</string>
    <key>CFBundleIdentifier</key>
    <string>com.apple.WorkgroupManager</string>
    <key>CFBundleShortVersionString</key>
    <string>10.5.5</string>
    <key>minimum_update_version</key>
    <string>10.0</string>
</dict>
```

Munki looks for the application at the specified path. If no path is specified, Munki will look for any installed application with a matching CFBundleName or CFBundleIdentifier. Once found, the application's version is compared to CFBundleShortVersionString.  All of these values (CFBundleName, CFBundleIdentifier, and CFBundleShortVersionString)  can be found in an application's Contents/Info.plist.  

If (optional) *minimum_update_version* is supplied, only installed versions of the app of version # >= *minimum_update_version* will be matched.

#### bundle type

```xml
<dict>
    <key>type</key>
    <string>bundle</string>
    <key>path</key>
    <string>/Applications/Server/Server Assistant.app/Contents/Plug-ins/BackupServer.bundle</string>
    <key>CFBundleShortVersionString</key>
    <string>10.5.1</string>
    <key>minimum_update_version</key>
    <string>10.0</string>
</dict>
```

A more generic bundle comparison, this time found by path.  If the *bundle* is found at the given path, the CFBundleShortVersionString is compared with the CFBundleShortVersionString in *bundle's* Contents/Info.plist.

Once again, if (optional) *minimum_update_version* is supplied, only installed versions of the bundle of version # >= *minimum_update_version* will be matched.

#### plist type

```xml
<dict>
    <key>type</key>
    <string>plist</string>
    <key>path</key>
    <string>/Applications/Server/Server Admin.app/Contents/Info.plist</string>
    <key>CFBundleShortVersionString</key>
    <string>10.5.3</string>
    <key>minimum_update_version</key>
    <string>10.0</string>
</dict>
```

A generic *plist* comparison which might be useful for Info.plists or version.plists in odd locations.

Once again, if (optional) *minimum_update_version* is supplied, only installed versions of the plist of version # >= *minimum_update_version* will be matched.

#### file type

```xml
<dict>
    <key>type</key>
    <string>file</string>
    <key>path</key>
    <string>/var/db/b.receiptdb</string>
    <key>md5checksum</key>
    <string>375bb4dca4624474019338a5c1246f82</string>
</dict>
```

The attribute *path* is checked for existence.  If the key *md5checksum* exists, the checksum of the *file* on disk is compared with the provided checksum.

### Creating installs arrays

The easiest way to create `installs` array items is to install the software, and then use the [[makepkginfo]] tool, providing paths to the items:

`makepkginfo -f /Applications/Adobe\ Photoshop\ 2026/Adobe\ Photoshop\ 2026.app`

This creates a partial pkginfo containing an installs array you can then copy and paste into another (full) pkginfo.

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
			<key>CFBundleIdentifier</key>
			<string>com.adobe.Photoshop</string>
			<key>CFBundleName</key>
			<string>Photoshop 2026</string>
			<key>CFBundleShortVersionString</key>
			<string>27.2.0</string>
			<key>CFBundleVersion</key>
			<string>27.2.0</string>
			<key>minosversion</key>
			<string>13.0</string>
			<key>path</key>
			<string>/Applications/Adobe Photoshop 2026/Adobe Photoshop 2026.app</string>
			<key>type</key>
			<string>application</string>
			<key>version_comparison_key</key>
			<string>CFBundleShortVersionString</string>
		</dict>
	</array>
	<key>minimum_os_version</key>
	<string>13.0</string>
</dict>
</plist>
```