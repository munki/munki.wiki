### Introduction

Munki supports embedding distribution package ChoiceChangesXML information into a pkginfo item to customize the installation of a package.

### Details

It's possible to customize (some) package installs with Apple's installer using a "ChoiceChangesXML" file.
This is a snippet of plist-compatible XML that modifies package selection choices when installing a package. See `man installer` for more information.

In the GUI Installer.app, you may sometimes see packages that offer customization:
<img width="620" height="448" alt="image" src="https://github.com/user-attachments/assets/e75794e3-a974-4f35-a122-8fe3af1bf047" />

Clicking the Customize... button gives you a view where you can customize which components are installed:

<img width="620" height="448" alt="image" src="https://github.com/user-attachments/assets/8973bd8d-89f5-43ba-a08d-1d8424ccc2ab" />

Many distribution packages can be customized even if the option is not available via the GUI. You can generate a "ChoiceChangesXML" file and provide it to the command-line installer to customize the install.

Munki supports embedding this ChoiceChangesXML information into a pkginfo item to customize the package install.

With `/usr/sbin/installer`, you can generate a template ChoiceChangesXML file like so:

```bash
installer -showChoiceChangesXML -pkg /path/to/pkg -target /
```

Let's use a Google Drive package as an example:

```bash
installer -showChoiceChangesXML -pkg GoogleDrive-119.0.2.pkg -target /
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<array>
	<dict>
		<key>attributeSetting</key>
		<true/>
		<key>choiceAttribute</key>
		<string>visible</string>
		<key>choiceIdentifier</key>
		<string>installer_choice_1</string>
	</dict>
	<dict>
		<key>attributeSetting</key>
		<true/>
		<key>choiceAttribute</key>
		<string>enabled</string>
		<key>choiceIdentifier</key>
		<string>installer_choice_1</string>
	</dict>
	<dict>
		<key>attributeSetting</key>
		<integer>1</integer>
		<key>choiceAttribute</key>
		<string>selected</string>
		<key>choiceIdentifier</key>
		<string>installer_choice_1</string>
	</dict>
	<dict>
		<key>attributeSetting</key>
		<true/>
		<key>choiceAttribute</key>
		<string>visible</string>
		<key>choiceIdentifier</key>
		<string>installer_choice_2</string>
	</dict>
	<dict>
		<key>attributeSetting</key>
		<true/>
		<key>choiceAttribute</key>
		<string>enabled</string>
		<key>choiceIdentifier</key>
		<string>installer_choice_2</string>
	</dict>
	<dict>
		<key>attributeSetting</key>
		<integer>1</integer>
		<key>choiceAttribute</key>
		<string>selected</string>
		<key>choiceIdentifier</key>
		<string>installer_choice_2</string>
	</dict>
	<dict>
		<key>attributeSetting</key>
		<true/>
		<key>choiceAttribute</key>
		<string>visible</string>
		<key>choiceIdentifier</key>
		<string>installer_choice_3</string>
	</dict>
	<dict>
		<key>attributeSetting</key>
		<true/>
		<key>choiceAttribute</key>
		<string>enabled</string>
		<key>choiceIdentifier</key>
		<string>installer_choice_3</string>
	</dict>
	<dict>
		<key>attributeSetting</key>
		<integer>1</integer>
		<key>choiceAttribute</key>
		<string>selected</string>
		<key>choiceIdentifier</key>
		<string>installer_choice_3</string>
	</dict>
	<dict>
		<key>attributeSetting</key>
		<true/>
		<key>choiceAttribute</key>
		<string>visible</string>
		<key>choiceIdentifier</key>
		<string>installer_choice_4</string>
	</dict>
	<dict>
		<key>attributeSetting</key>
		<true/>
		<key>choiceAttribute</key>
		<string>enabled</string>
		<key>choiceIdentifier</key>
		<string>installer_choice_4</string>
	</dict>
	<dict>
		<key>attributeSetting</key>
		<integer>1</integer>
		<key>choiceAttribute</key>
		<string>selected</string>
		<key>choiceIdentifier</key>
		<string>installer_choice_4</string>
	</dict>
</array>
</plist>
```

There are 4 subpackage choices and 3 choiceAttributes ("visible", "enabled", and "selected") for each choice, for a total of 12 dictionaries inside the array. Changing the "visible" and "enabled" attributes only affects their display in Installer.app; to control what is installed, we need to control the "selected" choiceAttributes.  We can delete the other choiceAttributes, and are left with:

```xml
<array>
	<dict>
		<key>attributeSetting</key>
		<integer>1</integer>
		<key>choiceAttribute</key>
		<string>selected</string>
		<key>choiceIdentifier</key>
		<string>installer_choice_1</string>
	</dict>
	<dict>
		<key>attributeSetting</key>
		<integer>1</integer>
		<key>choiceAttribute</key>
		<string>selected</string>
		<key>choiceIdentifier</key>
		<string>installer_choice_2</string>
	</dict>
	<dict>
		<key>attributeSetting</key>
		<integer>1</integer>
		<key>choiceAttribute</key>
		<string>selected</string>
		<key>choiceIdentifier</key>
		<string>installer_choice_3</string>
	</dict>
	<dict>
		<key>attributeSetting</key>
		<integer>1</integer>
		<key>choiceAttribute</key>
		<string>selected</string>
		<key>choiceIdentifier</key>
		<string>installer_choice_4</string>
	</dict>
</array>
```

Note that I've also removed the plist "wrapper" from around the array. We are going to later add this array to a pkginfo file and we don't want the plist wrapper.

Some packages have more descriptive `choiceIdentifier`s but sadly, this one just has generic "installer_choice_1" through "installer_choice_4". We need to figure out what these identifiers refer to.

We can use `pkgutil` to expand the package:
```
pkgutil --expand GoogleDrive-119.0.2.pkg googledrive_expanded
```
Then look at the Distribution file within:
```
cat googledrive_expanded/Distribution
```
or
```
open -e googledrive_expanded/Distribution
```
to open it in TextEdit.

Inside that Distribution file we can see
```xml
    <choices-outline>
        <line choice="installer_choice_1"/>
        <line choice="installer_choice_2"/>
        <line choice="installer_choice_3"/>
        <line choice="installer_choice_4"/>
    </choices-outline>
    <choice id="installer_choice_1" title="GoogleUpdater" description="">
        <pkg-ref id="com.google.GoogleUpdater"/>
    </choice>
    <choice id="installer_choice_2" title="Google Drive Intel" description="">
        <pkg-ref id="com.google.drivefs.x86_64"/>
    </choice>
    <choice id="installer_choice_3" title="Google Drive Arm" description="">
        <pkg-ref id="com.google.drivefs.arm64"/>
    </choice>
    <choice id="installer_choice_4" title="GSuite Shortcuts" description="">
        <pkg-ref id="com.google.drivefs.shortcuts"/>
    </choice>
```

- "installer_choice_1" is "GoogleUpdater"  
- "installer_choice_2" is "Google Drive Intel"  
- "installer_choice_3" is "Google Drive Arm"  
- "installer_choice_4" is "GSuite Shortcuts"

If we don't want to install the GSuite Shortcuts (for example) we'd change the `attributeSetting` to 0 for `choiceAttribute` "selected" for `choiceIdentifier` "installer_choice_4":

```xml
<array>
	<dict>
		<key>attributeSetting</key>
		<integer>1</integer>
		<key>choiceAttribute</key>
		<string>selected</string>
		<key>choiceIdentifier</key>
		<string>installer_choice_1</string>
	</dict>
	<dict>
		<key>attributeSetting</key>
		<integer>1</integer>
		<key>choiceAttribute</key>
		<string>selected</string>
		<key>choiceIdentifier</key>
		<string>installer_choice_2</string>
	</dict>
	<dict>
		<key>attributeSetting</key>
		<integer>1</integer>
		<key>choiceAttribute</key>
		<string>selected</string>
		<key>choiceIdentifier</key>
		<string>installer_choice_3</string>
	</dict>
	<dict>
		<key>attributeSetting</key>
		<integer>0</integer>
		<key>choiceAttribute</key>
		<string>selected</string>
		<key>choiceIdentifier</key>
		<string>installer_choice_4</string>
	</dict>
</array>
```

If that's the only change we want, we could further simplify the xml like so:
```xml
<array>
	<dict>
		<key>attributeSetting</key>
		<integer>0</integer>
		<key>choiceAttribute</key>
		<string>selected</string>
		<key>choiceIdentifier</key>
		<string>installer_choice_4</string>
	</dict>
</array>
```
(and that is my recommendation -- that you include only the items you are specifically changing from the default.)

We can then add this plist/XML snippet to a pkginfo item. The key is "installer_choices_xml":

```xml
<key>installer_choices_xml</key>
<array>
	<dict>
		<key>attributeSetting</key>
		<integer>0</integer>
		<key>choiceAttribute</key>
		<string>selected</string>
		<key>choiceIdentifier</key>
		<string>installer_choice_4</string>
	</dict>
</array>
```

When installing, Munki will pass this ChoiceChangesXML to `/usr/sbin/installer` to customize the installation of the Google Drive package, causing it to skip the install of the "GSuite Shortcuts". You can use this same technique to customize the installation of most distribution-style packages.

If you change what is installed via this technique, the "receipts" array generated by `makepkginfo`/`munkiimport` is likely to contain receipts for components that aren't (now) installed. This can cause Munki to offer the item repeatedly for installation, since the items it's looking for to verify installed state are not present. You may need to add an installs array, or edit the receipts array (possibly marking some receipts as optional). See [[How Munki Decides What Needs To Be Installed]] for even more information on this topic.

For this Google Drive install, the recommended installs array would list the Google Drive application, and would look like this:

```xml
	<key>installs</key>
	<array>
		<dict>
			<key>CFBundleIdentifier</key>
			<string>com.google.drivefs</string>
			<key>CFBundleName</key>
			<string>Google Drive</string>
			<key>CFBundleShortVersionString</key>
			<string>119.0</string>
			<key>CFBundleVersion</key>
			<string>119.0.2</string>
			<key>minosversion</key>
			<string>12.1.0</string>
			<key>path</key>
			<string>/Applications/Google Drive.app</string>
			<key>type</key>
			<string>application</string>
			<key>version_comparison_key</key>
			<string>CFBundleVersion</string>
		</dict>
	</array>
```
