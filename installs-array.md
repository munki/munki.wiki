#### installs array item: application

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

#### installs array item: bundle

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

##### installs array item: plist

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

#### installs array item: file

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

The easiest way to create the *installs* item keys is to install the software, and then use the [[makepkginfo]] tool providing paths to the items:

`makepkginfo -f /Applications/Adobe\ Photoshop\ 2026/Adobe\ Photoshop\ 2026.app`

This creates a partial pkginfo containing an installs array you can then copy and paste into another (full) pkginfo.