### Introduction

Using installed application information in conditional expressions

### Details

Munki 6.5 (starting with beta 2) adds a new "built-in" information source that can be used in a manifest's [conditional_items](Conditional-Items) or an [installable_condition](Pkginfo-Files#installable_condition) in a pkginfo: "applications".

This is an array of dictionaries describing currently-installed applications. Each dictionary has the keys `bundleid`, `name`, `path`, and `version`, like so:

```xml
<dict>
	<key>bundleid</key>
	<string>com.microsoft.Word</string>
	<key>name</key>
	<string>Word</string>
	<key>path</key>
	<string>/Applications/Microsoft Word.app</string>
	<key>version</key>
	<string>16.82</string>
</dict>
```
Apart from `path`, the application data comes from the application's Info.plist if available. `name` is `CFBundleName`, `bundleid` is `CFBundleIdentifier`, and `version` is `CFBundleShortVersionString`.

#### Caution

The available application data is _very similar_, but not identical, to the data available in `/Library/Managed Installs/ApplicationInventory.plist`. The same application as above in ApplicationInventory.plist is stored like this:

```
	<dict>
		<key>CFBundleName</key>
		<string>Word</string>
		<key>bundleid</key>
		<string>com.microsoft.Word</string>
		<key>name</key>
		<string>Microsoft Word</string>
		<key>path</key>
		<string>/Applications/Microsoft Word.app</string>
		<key>version</key>
		<string>16.82</string>
	</dict>
```

Specifically, for the application data available for conditional items:
  - The value of the `name` key is the CFBundleName for the application, and _not_ the filesystem name.
  - The `CFBundleName` key and value is not present.

In `/Library/Managed Installs/ApplicationInventory.plist`, the value of the `name` key is actually calculated: it is the last component of the value of the `path` key, with any ".app" extension removed.

This difference between the name of the app in the filesystem and the CFBundleName is important, as these are not always the same for specific apps. For example, Microsoft Word and Microsoft Excel have CFBundleNames of "Word" and "Excel", respectively, so a predicate like `ANY applications.name == "Microsoft Word"` may not return the results you expect. You'd instead need to use `ANY applications.name == "Word"` or `ANY applications.path ENDSWITH "Microsoft Word.app"` or `ANY applications.bundleid == "com.microsoft.Word"` to determine if Microsoft Word was present.


### Predicate examples

#### Any version of Microsoft Word is installed in /Applications

```xml
    <key>condition</key>
    <string>ANY applications.path == "/Applications/Microsoft Word.app"</string>
```

#### Any version of Microsoft Word is installed anywhere

```xml
    <key>condition</key>
    <string>ANY applications.path ENDSWITH "Microsoft Word.app"</string>
```
or
```xml
    <key>condition</key>
    <string>ANY applications.bundleid == "com.microsoft.Word"</string>
```

#### Any Adobe app is installed

```xml
    <key>condition</key>
    <string>ANY applications.bundleid BEGINSWITH "com.adobe."</string>
```

#### A specific version of an app is installed

This one is a bit trickier and makes use of the underdocumented "SUBQUERY" feature of NSPredicates. Here we query for all applications where the bundleid is "com.microsoft.Word" and the version is "16.82"; then we ask if the resulting list has any items:
```xml
    <key>condition</key>
    <string>SUBQUERY(applications, $app, $app.bundleid == "com.microsoft.Word" AND $app.version == "16.82").@count > 0</string>
```

Since versions are strings, you cannot reliably query for apps that are greater than or less than a certain version, as it will do simple string comparisons and not "version-number-aware" comparisons. Version "16.100" will compare as _lower_ than version "16.82", for example, and version "16.9" will compare as _higher_ than version "16.82".

NSPredicates do support LIKE and MATCHES (for regex) comparisions, so with effort, one might be able to cobble together an expression that works for some needs.


### Usage examples

There are other ways to cause items to be installed if some specific app ins installed. Generally if you want "Foo" to be installed on all machines where "Bar" is present, you mark "Foo" as an [update_for](Pkginfo-Files#update_for) "Bar" (and make "Bar" a [managed install](Manifests#managed_installs) or [managed update](Manifests#managed_updates). But this requires "Bar" to actually be in your Munki repo.

Perhaps you've stopped importing Adobe applications into your Munki repo, and instead are having your users use the Adobe Creative Cloud Desktop application to install Adobe applications. But you also need machines with, say, Adobe Photoshop 2024 installed to have some special add-on installed as well. One way to handle this with the new "applications" info source:

```xml
<key>conditional_items</key>
<array>
    <dict>
        <key>condition</key>
        <string>ANY applications.path == "/Applications/Adobe Photoshop 2024/Adobe Photoshop 2024.app"</string>
        <key>managed_installs</key>
        <array>
            <string>SomePhotoshop2024AddOn</string>
        </array>
    </dict>
</array>
```

Or perhaps you want to trigger the removal of some old app once a replacement is installed:

```xml
<key>conditional_items</key>
<array>
    <dict>
        <key>condition</key>
        <string>ANY applications.path == "/Applications/AppFromNewVendor.app"</string>
        <key>managed_uninstalls</key>
        <array>
            <string>AppFromOldVendor</string>
        </array>
    </dict>
</array>
```
This sort of thing is harder to do with Munki's update_for/requires functionality.

You could also use this to make certain items available for [optional install](Manifests#optional_installs) only if a certain app is already present:

```xml
<key>conditional_items</key>
<array>
    <dict>
        <key>condition</key>
        <string>ANY applications.path ENDSWITH "Adobe Photoshop 2024.app"</string>
        <key>optional_installs</key>
        <array>
            <string>AnAddOnForPhotoshop2024</string>
            <string>AnotherAddOnForPhotoshop2024</string>
        </array>
    </dict>
</array>
```

If you want to offer the Sonoma upgrade to all Macs that don't have some important yet currently-incompatible-with-Sonoma app installed:

```xml
<key>conditional_items</key>
<array>
    <dict>
        <key>condition</key>
        <string>NOT (ANY applications.path ENDSWITH "IncompatibleApp.app")</string>
        <key>optional_installs</key>
        <array>
            <string>InstallSonoma</string>
        </array>
    </dict>
</array>
```

### More implementation notes

Unlike other conditional "facts", the value of the "applications" data is not written to /Library/Managed Installs/ManagedInstallReport.plist under the `Conditions` key. The same application data (with minor formatting changes) is available in /Libarary/Managed Installs/ApplicationInventory.plist. Adding it also to /Library/Managed Installs/ManagedInstallReport.plist would make that plist nearly unreadable and huge in size. It also might have adverse effects on other software that uses the info from ManagedInstallReport.plist -- software like MunkiReport and Sal, for example.