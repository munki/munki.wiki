Optional keys in pkginfo can allow you to define dependencies or relationships between items.

There are two kinds of dependency/relationship keys, which define how various install items are related to each other. This provides a mechanism for Munki to automatically discover related items without the admin having to explicitly include one or many of them in a manifest, as long as Munki has the related item in an accessible catalog.

### requires

**requires** are prerequisites: package B requires package A be installed first. Package A may be in the manifest, but only its inclusion in a catalog accessible from the intended computer is needed.
If package B is removed, package A is unaffected.

The **requires** key has an array as its value, as a given item could require multiple items to be installed first.

```xml
<key>requires</key>
<array>
    <string>XcodeTools</string>
</array>
```

With **requires**, if you remove an item A that is required by an item B, both A and B will be removed, since presumably B will be broken without A. An example:  let's say you have a Photoshop plugin. It requires that Photoshop be installed in order to operate, so it specifies Photoshop in its **requires** attribute. Later you remove Photoshop, managedsoftwareupdate sees that there is a plugin installed that requires Photoshop, so it removes the plugin as well.

No checking is done for circular dependencies - so don't make any.

```xml
<key>requires</key>
<array>
    <string>XcodeTools</string>
</array>
```

If the above dependencies key was included in the pkginfo for ServerAdminTools, it would ensure that XcodeTools was installed before installing ServerAdminTools.  On removal, if you tried to remove XcodeTools, ServerAdminTools would also be removed.

### update_for

This is also a list of other pkginfo items.
When processing managed_installs, Munki looks at each item in turn. When considering item 'A', if it is installed, or scheduled to be installed, Munki looks through the available catalogs, looking for other items that declare that they are updates for 'A'. If it finds any, and they are not currently installed, it adds them to the install list.

As with **requires** above, this provides a mechanism for Munki to automatically discover new updates for items without the admin having to edit existing manifest files. Items that declare (via update_for) they are updates for other items generally are *not* added to a manifest; Munki finds and applies them "automatically".

Some examples:

```xml
    <key>name</key>
    <string>PhotoshopCameraRaw</string>
    <key>version</key>
    <string>5.5.0.0.0</string>
    <key>update_for</key>
    <array>
    	 <string>PhotoshopCS4</string>
    	 <string>AdobeCS4DesignStandard</string>
    </array>
```

and

```xml
        <key>name</key>
        <string>iWork09_Update</string>
        <key>version</key>
        <string>4.0.3.0.0</string>
        <key>requires</key>
        <array>
          <string>iWork09_Update-4.0.2.0.0</string>
        </array>
        <key>update_for</key>
        <array>
          <string>iWork09</string>
        </array>
```

Note that you would not use this for new versions of a package - these would simply have the same name as the older package, but a higher version number. But some (much?) commercial software packages its updates as updaters or "patches", in which the new package is added to the existing package, instead of replacing it. The **update_for** key identifies these and provides the "parent" packages they update.

Note also this construction: 

```xml
    <string>iWork09_Update-4.0.2.0.0</string>
```

This tells Munki to look for a specific version (in this case '4.0.2.0.0') of 'iWork09_Update'.  Without the version extension, Munki always uses the most recent (or "highest") version it can find in the catalogs that are available. You can use this construction anywhere you'd refer to a package, including in the managed_installs key of a manifest.

When processing removals, if item 'A' is scheduled to be removed, any item that declares it is an update for 'A' is also scheduled for removal if it is installed.
