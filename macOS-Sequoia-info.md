Munki version 6.6.1 or later is recommended for use with macOS Sequoia.

### Sequoia Local Network Privacy Restriction

macOS Sequoia adds a user-facing [privacy prompt](https://developer.apple.com/videos/play/wwdc2020/10110/) when apps try to access resources on local area networks. Organizations that serve Munki resources from a server on the same LAN as their managed Macs may encounter this new prompt. See details on which types of network traffic can trigger this prompt here: [https://forums.developer.apple.com/forums/thread/663858](https://forums.developer.apple.com/forums/thread/663858)

### Dock Tile Management

macOS Sequoia extends background task management to also affect Dock tile extensions. Managed Software Center has a Dock Tile extension that allows its Dock icon to display the pending update count. If you'd like to prevent users from turning the Dock tile off, you can deploy a `com.apple.servicemanagement` profile via MDM.  
See https://developer.apple.com/documentation/devicemanagement/servicemanagementmanagedloginitems for more info about this type of profile.

You should be able to specify a rule that matches Managed Software Center's CFBundleIdentifier or the code signing Team Identifier for Managed Software Center. Examples below:

```xml
<key>PayloadType</key>
<string>com.apple.servicemanagement</string>
<key>Rules</key>
<array>
    <dict>
	<key>Comment</key>
	<string>Approves based on MSC's CFBundleIdentifier</string>
	<key>RuleType</key>
	<string>BundleIdentifier</string>
	<key>RuleValue</key>
	<string>com.googlecode.munki.ManagedSoftwareCenter</string>
    </dict>
    <dict>
	<key>Comment</key>
	<string>Approves based on code signing Team Identifier</string>
	<key>RuleType</key>
	<string>TeamIdentifier</string>
	<key>RuleValue</key>
	<string>T4SK8ZXCXG</string> // this is the MacAdmins Open Source team identifier
    </dict>
</array>
```

### Bundle-style packages

macOS Sequoia drops support for bundle-style packages: Installer.app and `/usr/sbin/installer` will no longer install this style of package. (Bundle-style packages are packages that are actually a directory or folder, as opposed to a single file.)
Munki does not (and will not) have any particular mitigation for this issue: you'll need to find any bundle-style packages in your repo and, if you still need to install the software in these packages, repackage the software into a flat package. [munki-pkg](https://github.com/munki/munki-pkg) can help with some simple conversions here as it can import simple bundle packages and create a new package project, which you can then use to create a flat package.  
[Here](https://github.com/munki/macadmin-scripts/blob/main/munki_bundle_pkg_finder.py) is a script you can use to help you find bundle-style packages in your repo.
```
