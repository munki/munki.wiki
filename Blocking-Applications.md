### Introduction

Munki supports the concept of "blocking applications". This causes Munki to skip unattended installs or uninstalls if certain applications are running, and causes Managed Software Center.app to warn the user to quit conflicting applications if they are running when the user chooses to update without logging out.

### Details

Munki will skip any unattended installs or unattended uninstalls if:

- There is a `blocking_applications` key in the pkginfo, and any application listed is running, or
- There is no `blocking_applications` key in the pkginfo, and any application in the **`installs`** list (if it exists) is running.

Additionally, using similar logic as above, Managed Software Update.app will display an alert asking the user to quit any blocking apps that are running if the user chooses to update without logging out.

The `blocking_applications` list may be added to the pkginfo for any package, and takes this form:

```xml
    <key>blocking_applications</key>
    <array>
    	<string>Firefox</string>
    	<string>Safari</string>
    	<string>Opera</string>
    </array>
```

or

```xml
    <key>blocking_applications</key>
    <array>
    	<string>Firefox.app</string>
    	<string>Safari.app</string>
    	<string>Opera.app</string>
    </array>
```

This sample `blocking_applications` list would be suitable for use with the Adobe Flash Player installation package.

The string used to identify the application should be the name of the application bundle -- the ".app" extension is optional. Apps do not have to be installed or managed by Munki to be included in a blocking_applications list.

Even though it might be useful to block on faceless background applications (like iTunesHelper) or other processes, since normal users do not have the ability to easily quit such processes, don't use them as blocking_applications; instead specify the item needs a logout or restart as applicable (alternately, a `preinstall_script` could quit these processes if that can be done safely). It would be confusing and frustrating for a user to be notified that installation cannot continue because "Microsoft Database Daemon" is running.

#### blocking_applications vs. installs
If there is no `blocking_applications` array, and there is an `installs` array containing one or more applications, Munki will use those applications as a substitute `blocking_applications` array. This can be convenient, as Munki can "automagically" discover blocking applications for drag-n-drop dmg installs. If you need to override this behavior, simply create an actual `blocking_applications` array listing the actual applications you want to block an install. If you want NO applications to block an install, provide an _empty_ `blocking_applications` array.

```xml
<key>blocking_applications</key>
<array>
</array>
```

#### Caution: --installonly flag can ignore blocking_applications
Blocking applications works when you run `managedsoftwareupdate --auto` or use Managed Software Center.app. In versions of Munki prior to version 7.1, if you run `managedsoftwareupdate --installonly`, Munki will ignore any blocking applications, and will just install, potentially causing user data loss. In Munki 7.1 or later, add the `--force` flag to cause `managedsoftwareupdate` to ignore blocking applications and install.


#### Deep dive on implementation

Here are some notes on the current implementation of blocking applications. With this additional knowledge, you may be use the blocking applications feature to block on non-application processes, or (more likely) prevent unintentional matching against processes that share a name with the the apps you do want to block against.

`blocking_applications` is an array of strings. `managedsoftwareupdate` uses `ps -axo command=` to get a list of the full paths of currently-running processes.

For each string in the `blocking_applications` array:

If the string starts with "/", `managedsoftwareupdate` looks for an _exact match_ in that list of currently-running process paths. In other words, If the string is "/usr/sbin/softwareupdate", the list is checked for that exact string.

Otherwise, if the string ends with ".app", it looks for items containing `"/" + appname + "/Contents/MacOS/"` in the list. In other words, a string of "Firefox.app" would cause it to look at the list of running items, looking for a path containing "/Firefox.app/Contents/MacOS/".

If the string does not start with a "/" and does not end with ".app", `managedsoftwareupdate` first tries to match as though the string is an executable name. The list is searched to find any item that ends with "/" + appname. A blocking_applications item of "softwareupdate" would trigger a search through the list of paths of running processes for a path that ends with "/softwareupdate" (and therefore match if "/usr/sbin/softwareupdate" is in the list of paths of running processes.

If that search fails to find anything, `managedsoftwareupdate` does one last check before giving up. It searches the list for anything containing `"/" + appname + ".app/Contents/MacOS/"`. This means a `blocking_applications` item of "Firefox" would end up searching for `"/Firefox.app/Contents/MacOS/"`.

In the case where there is no `blocking_applications` array, and `managedsoftwareupdate` uses applications found in the `installs` array, it uses the "basename" of the path of each application item in the `installs` array. For example, given this `installs` array:
```xml
	<key>installs</key>
	<array>
		<dict>
			<key>CFBundleIdentifier</key>
			<string>org.mozilla.firefox</string>
			<key>CFBundleName</key>
			<string>Firefox</string>
			<key>CFBundleShortVersionString</key>
			<string>136.0.1</string>
			<key>CFBundleVersion</key>
			<string>13625.3.10</string>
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

The string "Firefox.app" would be used as a virtual `blocking_applications` item.

Knowing these details may help you avoid accidentally matching on unexpected processes, like background helper processes that might live in the main application's bundle.