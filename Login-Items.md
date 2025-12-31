As of macOS Ventura, there is a section in System Settings called "Login Items". Its purpose is to show which apps may have processes that either run in the background, or perform any task at a certain interval. Apple's intention here is to notify the user of items that are added to their system, and provide the option to disable those items. The problem with this is that most of these items are not labeled in a meaningful way, or described with any detail so users may be tempted to disable them. 

In addition, the user will be notified when these items are initially installed, or updated, which will likely result in the user curiously looking at these login items and possibly disabling them.

As an administrator you need to ensure management tools remain operational, so you will need to prevent Munki items from being disabled intentionally or accidentally. 

To prevent users from disabling these "Login Items", you will need to deploy a profile from your MDM which manages the `com.apple.servicemanagement` payload. 

How to configure the profile will vary between MDM vendors, so we will keep this as generic as possible. If your MDM has a payload type for "Login Items" or "Background Applications" (naming will vary), you should use that. Otherwise, you could use a "custom" payload as shown below. 

```
<dict>
	<key>PayloadType</key>
	<string>com.apple.servicemanagement</string>
	<key>Rules</key>
	<array>
		<dict>
			<key>Comment</key>
			<string>Munki</string>
			<key>RuleType</key>
			<string>LabelPrefix</string>
			<key>RuleValue</key>
			<string>com.googlecode.munki</string>
		</dict>
	</array>
</dict>
```

Although Munki has around a half dozen login items, they can all be configured with a single setting via the `LabelPrefix` of `com.googlecode.munki`. 

If/when all Munki components are signed, we will be able to use the preferred setting of `BundleID` for this setting. Check back on this page as updates become available to the MunkiTools. 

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

## More Information

https://support.apple.com/guide/deployment/managed-login-items-payload-settings-dep07b92494/web

https://n8felton.wordpress.com/2022/10/24/login-and-background-item-management-in-macos-ventura-13/