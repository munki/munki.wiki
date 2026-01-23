### Introduction

A particularly problematic software distribution mechanism is the use of a custom installer application. Instead of providing a standard Apple installer package, some vendors provide an "Install Foo.app" application. (If you think about it, Apple has done this, too, with their applications that install macOS.) Generally these applications are designed for interactive use. A user launches the application, then interacts with it (clicking buttons, typing info) in order to install the vendor software. The user must generally be an admin, as well.

Munki cannot run such an application to perform an install. (Technically, yes, Munki could _launch_ such an application, but it could not interact with it to actually perform the install.) Fortunately, at least in some cases, the vendors also provide a command-line method to invoke the application or tools within it to perform the install.

This gives us an opening. Munki can copy items from a disk image to the local disk, and it supports a "postinstall_script". We can combine those to install software distributed in this way. We can use Munki's `installer_type` of "copy_from_dmg" to cause Munki to copy the vendor's installer app to the local disk, then use the `postinstall_script` to run the command-line method of performing the install.

### Example

More than one vendor has shipped installers based on BitRock InstallBuilder. For a specific example I will use Maxon's "ZBrush". For the 2026.1.1 release, they ship a disk image containing "Maxon ZBrush 2026.1.1 Installer.app".

I start by importing the disk image, telling Munki to copy the installer app to /tmp:
```
munkiimport ~/Downloads/Maxon_ZBrush_2026.1.1_Installer.dmg -i "Maxon ZBrush 2026.1.1 Installer.app" -d /tmp
```

#### items_to_copy
We can look at a portion of the resulting pkg info:
```xml
	<key>items_to_copy</key>
	<array>
		<dict>
			<key>destination_path</key>
			<string>/tmp</string>
			<key>source_item</key>
			<string>Maxon ZBrush 2026.1.1 Installer.app</string>
		</dict>
	</array>
```
We can see that Munki will copy the installer app to the /tmp directory.

#### postinstall_script
To do the actual installation, we need to add a `postinstall_script`:
```xml
	<key>postinstall_script</key>
	<string>#!/bin/sh
# run the installer
"/tmp/Maxon ZBrush 2026.1.1 Installer.app/Contents/MacOS/installbuilder.sh" --mode unattended
rc=$?
/bin/rm -r "/tmp/Maxon ZBrush 2026.1.1 Installer.app"
exit $rc
	</string>
```
You may (rightfully) wonder "Where did you get that script?" I wrote it myself, after reading documentation on Maxon's site, Bitrock's site, and other web resources where people dealt with BitRock InstallMaker apps. (Now this webpage becomes another resource!) How did I determine this was a BitRock InstallBuilder installer? That, I am afraid, is lost to the mists of antiquity, as ZBrush has been distributed via BitRock InstallBuilder for a very long time. But there are some clues inside the app bundle if you look. (There are many resources with the name "installbuilder", for example.)

The `postinstall_script` simply runs a tool inside the app bundle (with `--mode unattended` as an option, which in this case stops it from presenting a GUI while it installs), and then removes the app from /tmp.

#### (Bonus) uninstall_script
It turns out this product also supports a command-line uninstall, using a very similar tool.
```xml
	<key>uninstall_method</key>
	<string>uninstall_script</string>
	<key>uninstall_script</key>
	<string>#!/bin/sh
"/Applications/Maxon ZBrush 2026/Uninstall/Uninstall Maxon ZBrush.app/Contents/MacOS/installbuilder.sh" --mode unattended
rc=$?
/bin/rm -r "/Applications/Maxon ZBrush 2026"
exit $rc
	</string>
```
In this case, the script calls the command-line tool (which was installed by the ZBrush installer), and then does a final cleanup by removing the "/Applications/Maxon ZBrush 2026" directory.

#### installs array
When you originally import the disk image using `munkiimport`:
```
munkiimport ~/Downloads/Maxon_ZBrush_2026.1.1_Installer.dmg -i "Maxon ZBrush 2026.1.1 Installer.app" -d /tmp
```
It generates an installs array like this:
```xml
	<key>installs</key>
	<array>
		<dict>
			<key>CFBundleIdentifier</key>
			<string>net.maxon.appinstaller</string>
			<key>CFBundleName</key>
			<string>ZBrush 2026.1.1</string>
			<key>CFBundleShortVersionString</key>
			<string>2026.1.1</string>
			<key>CFBundleVersion</key>
			<string>2026.1.1</string>
			<key>path</key>
			<string>/tmp/Maxon ZBrush 2026.1.1 Installer.app</string>
			<key>type</key>
			<string>application</string>
			<key>version_comparison_key</key>
			<string>CFBundleShortVersionString</string>
		</dict>
	</array>
```
It's pointing to the installer application we copied to `/tmp/Maxon ZBrush 2026.1.1 Installer.app`. But that's not very useful. One, we're _removing_ that once the install is complete; and two, this is not really the item we care about! Presumably we care about the actual ZBrush app that gets installed (eventually). So we'll need to manually generate a replacement `installs` array. We do that by installing ZBrush (either manually, or letting Munki do it with this partially-complete pkginfo). We then can run `makepkginfo` to generate a replacement installs array:
```
$ makepkginfo -f /Applications/Maxon\ ZBrush\ 2026/ZBrush.app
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
			<string>net.maxon.zbrush</string>
			<key>CFBundleName</key>
			<string>ZBrush</string>
			<key>CFBundleShortVersionString</key>
			<string>2026.1.1</string>
			<key>CFBundleVersion</key>
			<string>2026.1.1</string>
			<key>minosversion</key>
			<string>11.5</string>
			<key>path</key>
			<string>/Applications/Maxon ZBrush 2026/ZBrush.app</string>
			<key>type</key>
			<string>application</string>
			<key>version_comparison_key</key>
			<string>CFBundleShortVersionString</string>
		</dict>
	</array>
	<key>minimum_os_version</key>
	<string>11.5</string>
</dict>
</plist>
```
We can then replace the installs array in the pkginfo for ZBrush 2026.1.1 with one pointing to the app at `/Applications/Maxon ZBrush 2026/ZBrush.app`.

While we're at it, we might as well add the `minimum_os_version` detected here to the pkginfo. (It finds this info inside the app bundle.)

#### Final pkginfo

For reference, here's the final pkginfo for ZBrush 2026.1.1 (Note this is an example. For a working install of Maxon ZBrush, you will likely need to also install "MaxonApp", but that's outside the scope of this article, which is intended to demonstrate approaches and techniques, and not a complete solution.)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>autoremove</key>
	<false/>
	<key>catalogs</key>
	<array>
		<string>production</string>
	</array>
	<key>category</key>
	<string>Production</string>
	<key>description</key>
	<string>Digital sculpting and painting software by Maxon.</string>
	<key>developer</key>
	<string>Maxon</string>
	<key>display_name</key>
	<string>ZBrush 2026.1.1</string>
	<key>installer_item_hash</key>
	<string>073c49d9a155587879b5d1aca7eaef3407630b65949985bfae46953da74fdf5a</string>
	<key>installer_item_location</key>
	<string>apps/maxon/Maxon_ZBrush_2026.1.1_Installer-2026.1.1.dmg</string>
	<key>installer_item_size</key>
	<integer>3087197</integer>
	<key>installer_type</key>
	<string>copy_from_dmg</string>
	<key>installs</key>
	<array>
		<dict>
			<key>CFBundleIdentifier</key>
			<string>net.maxon.zbrush</string>
			<key>CFBundleName</key>
			<string>ZBrush</string>
			<key>CFBundleShortVersionString</key>
			<string>2026.1.1</string>
			<key>CFBundleVersion</key>
			<string>2026.1.1</string>
			<key>minosversion</key>
			<string>11.5</string>
			<key>path</key>
			<string>/Applications/Maxon ZBrush 2026/ZBrush.app</string>
			<key>type</key>
			<string>application</string>
			<key>version_comparison_key</key>
			<string>CFBundleShortVersionString</string>
		</dict>
	</array>
	<key>items_to_copy</key>
	<array>
		<dict>
			<key>destination_path</key>
			<string>/tmp</string>
			<key>source_item</key>
			<string>Maxon ZBrush 2026.1.1 Installer.app</string>
		</dict>
	</array>
	<key>minimum_os_version</key>
	<string>11.5</string>
	<key>name</key>
	<string>ZBrush2026</string>
	<key>postinstall_script</key>
	<string>#!/bin/sh
# run the installer
"/tmp/Maxon ZBrush 2026.1.1 Installer.app/Contents/MacOS/installbuilder.sh" --mode unattended
rc=$?
/bin/rm -r "/tmp/Maxon ZBrush 2026.1.1 Installer.app"
exit $rc
    </string>
	<key>unattended_install</key>
	<true/>
	<key>unattended_uninstall</key>
	<true/>
	<key>uninstall_method</key>
	<string>uninstall_script</string>
	<key>uninstall_script</key>
	<string>#!/bin/sh
"/Applications/Maxon ZBrush 2026/Uninstall/Uninstall Maxon ZBrush.app/Contents/MacOS/installbuilder.sh" --mode unattended
rc=$?
/bin/rm -r "/Applications/Maxon ZBrush 2026"
exit $rc
	</string>
	<key>uninstallable</key>
	<true/>
	<key>version</key>
	<string>2026.1.1</string>
</dict>
</plist>
```

### Conclusion

This general approach (copy_from_dmg + postinstall_script) can be used for any custom installation mechanism that can be called from the command line. Generally the main challenge is finding documentation on "unattended"/"silent"/"headless"/"non-interactive" installation. A second challenge is that in some cases, even though there is support for command-line installs, in practice, there are unwritten requirements/expectations (like there must be a currently-logged-in GUI user), or undesirable side effects (like an installation GUI that pops up and steals focus). Much trial-and-error and testing is required.