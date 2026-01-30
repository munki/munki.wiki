### Introduction

The most common task Munki is asked to perform is installing software. Munki has excellent support for two of primary ways third-party software is distributed for macOS: via Apple Installer packages, and via disk images.

> [!NOTE]
> Via the App Store is yet another common distribution mechanism for software on macOS, but Munki does not support triggering installs from the App Store. See [[App Store Apps]] for some possible alternatives.

### Simple examples

For much software distributed via Apple Installer package or disk image, importing it into Munki is fairly straightforward. You download the package or disk image from the vendor, and then use [`munkiimport`](munkiimport) to import it into your Munki repo.

#### Apple Installer package

One very common distribution format used by software vendors is the Apple installer package (sometimes referred to simply as "pkg").  
Here we import a Zoom package into our Munki repo:
```sh
$ munkiimport ~/Downloads/ZoomInstallerIT.pkg 
Analyzing installer item...
           Item name: Zoom # here munkiimport suggested "ZoomInstallerIT" as the name, but I changed it to simply "Zoom")
        Display name: Zoom # I chose this as well
         Description: Video conferencing application. # Also provided by me
             Version: 6.7.2.72191 # Suggested by munkiimport based on pkg metadata, and accepted
            Category: Communication # Provided by me
           Developer: zoom.us # Provided by me
  Unattended install: True # Edited by me, replacing the default "False"
Unattended uninstall: True # Edited by me, replacing the default "False"
            Catalogs: testing # Suggested by munkiimport due to configured preferences

Import this item? [y/N] y
Upload item to subdirectory: apps/zoom # Provided by me)
pkgsinfo/apps/zoom does not exist or is empty. Use this directory? [y/N] y
No existing product icon found.
Attempt to create a product icon? [y/N] y
Attempting to extract and upload icon...
Imported icons/Zoom_1.png, icons/Zoom_2.png, icons/Zoom_3.png, icons/Zoom_4.png 
    # Note it found four possible icons. I'll need to go back and choose one
Copying ZoomInstallerIT.pkg to repo...
Copied ZoomInstallerIT.pkg to pkgs/apps/zoom/ZoomInstallerIT-6.7.2.72191.pkg.
Edit pkginfo before upload? [y/N]: n
Saved pkginfo to pkgsinfo/apps/zoom/Zoom-6.7.2.72191.plist.
```
`munkiimport` analyzes the package, creates a pkginfo, and lets you edit some commonly-customized fields before uploading the pkg and the pkginfo to the repo. But there's a lot more to the generated pkginfo than you might think:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>_metadata</key>
	<dict>
		<key>created_by</key>
		<string>gneagle</string>
		<key>creation_date</key>
		<date>2026-01-23T00:01:25Z</date>
		<key>munki_version</key>
		<string>7.0.7.5468</string>
		<key>os_version</key>
		<string>26.2</string>
	</dict>
	<key>autoremove</key>
	<false/>
	<key>catalogs</key>
	<array>
		<string>testing</string>
	</array>
	<key>category</key>
	<string>Communication</string>
	<key>description</key>
	<string>Video conferencing application</string>
	<key>developer</key>
	<string>zoom.us</string>
	<key>display_name</key>
	<string>Zoom</string>
	<key>installed_size</key>
	<integer>780787</integer>
	<key>installer_item_hash</key>
	<string>916567f66e40418282d523f8fd49e72fb3e6eb8632069de70b4c1d97639e06ba</string>
	<key>installer_item_location</key>
	<string>apps/zoom/ZoomInstallerIT-6.7.2.72191.pkg</string>
	<key>installer_item_size</key>
	<integer>328000</integer>
	<key>name</key>
	<string>Zoom</string>
	<key>receipts</key>
	<array>
		<dict>
			<key>installed_size</key>
			<integer>780787</integer>
			<key>packageid</key>
			<string>us.zoom.pkg.videomeeting</string>
			<key>version</key>
			<string>6.7.2.72191</string>
		</dict>
	</array>
	<key>unattended_install</key>
	<true/>
	<key>unattended_uninstall</key>
	<true/>
	<key>uninstall_method</key>
	<string>removepackages</string>
	<key>uninstallable</key>
	<true/>
	<key>version</key>
	<string>6.7.2.72191</string>
</dict>
</plist>
```
There are several generated keys and values we were not asked about. You could still edit these, or add or remove keys -- just not directly with `munkiimport`.

Once the item is imported into Munki, you can test the install. For a test machine, you could add "Zoom" to `managed_installs` in a manifest for that test machine:
```xml
<key>managed_installs</key>
<array>
    <string>Zoom</string>
</array>
```
You could then run `managedsoftwareupdate` or Managed Software Center.app on the test machine and verify that Zoom installs (and optionally _uninstalls_) as expected.

#### Disk image

Another very common distribution format is disk image. A disk image is a file, that when opened, appears as a virtual disk volume. You can then copy items from the disk image to your Mac. (This metaphor made a lot more sense back in the days when using floppy disks, CDs, DVDs, or even "flash" drives was common --  a disk image was essentially a virtual floppy/CD/DVD.)  
Here we import Google Chrome from a disk image:
```
$ munkiimport ~/Downloads/googlechrome.dmg 
Analyzing installer item...
This item is similar to an existing item in the repo:
            Item name: GoogleChrome
         Display name: Google Chrome
          Description: Google's web browser!
              Version: 140.0.7339.186
  Installer item path: apps/Google Chrome-140.0.7339.186.dmg

Use existing item as a template? [y/N] y
Copying name: GoogleChrome
Copying unattended_install: True
Copying unattended_uninstall: True
Copying category: Internet
Copying developer: Google
```
In this example, we already had an older version of Chrome in the repo, so `munkiimport` asks if we'd like to use that previous item as a template. If we say yes, `munkiimport` copies certain fields from the previous version. It then continues as before and lets us confirm or modify certain fields;
```
           Item name: GoogleChrome
        Display name: Google Chrome
         Description: Google's web browser!
             Version: 144.0.7559.97
            Category: Internet
           Developer: Google
  Unattended install: True
Unattended uninstall: True
            Catalogs: testing
```
For all of these, the proposed values came from the previous version, with the exception of "Version" and "Catalogs". I simply hit return for each line to accept the proposed value. Let's continue.
```
Import this item? [y/N] y
Upload item to subdirectory: apps/google
Copying googlechrome.dmg to repo...
Copied googlechrome.dmg to pkgs/apps/google/googlechrome-144.0.7559.97.dmg.
Edit pkginfo before upload? [y/N]: n
Saved pkginfo to pkgsinfo/apps/google/GoogleChrome-144.0.7559.97.plist.
Rebuild catalogs? [y/N] y
```
Like in the package example, we confirm that we want to import the item, and the disk image and generated pkginfo file are copied to the Munki repo. Let's look at the generated pkginfo:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>_metadata</key>
	<dict>
		<key>created_by</key>
		<string>gneagle</string>
		<key>creation_date</key>
		<date>2026-01-23T00:26:16Z</date>
		<key>munki_version</key>
		<string>7.0.7.5468</string>
		<key>os_version</key>
		<string>26.2</string>
	</dict>
	<key>autoremove</key>
	<false/>
	<key>catalogs</key>
	<array>
		<string>testing</string>
	</array>
	<key>category</key>
	<string>Internet</string>
	<key>description</key>
	<string>Google's web browser!</string>
	<key>developer</key>
	<string>Google</string>
	<key>display_name</key>
	<string>Google Chrome</string>
	<key>installer_item_hash</key>
	<string>82882d52bac0f0c525229a7d34275ca365c36e8fd97ff1c6004dfb9d44eb2d88</string>
	<key>installer_item_location</key>
	<string>apps/google/googlechrome-144.0.7559.97.dmg</string>
	<key>installer_item_size</key>
	<integer>232169</integer>
	<key>installer_type</key>
	<string>copy_from_dmg</string>
	<key>installs</key>
	<array>
		<dict>
			<key>CFBundleIdentifier</key>
			<string>com.google.Chrome</string>
			<key>CFBundleName</key>
			<string>Chrome</string>
			<key>CFBundleShortVersionString</key>
			<string>144.0.7559.97</string>
			<key>CFBundleVersion</key>
			<string>7559.97</string>
			<key>minosversion</key>
			<string>12.0</string>
			<key>path</key>
			<string>/Applications/Google Chrome.app</string>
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
			<string>/Applications</string>
			<key>source_item</key>
			<string>Google Chrome.app</string>
		</dict>
	</array>
	<key>minimum_os_version</key>
	<string>12.0</string>
	<key>name</key>
	<string>GoogleChrome</string>
	<key>unattended_install</key>
	<true/>
	<key>unattended_uninstall</key>
	<true/>
	<key>uninstall_method</key>
	<string>remove_copied_items</string>
	<key>uninstallable</key>
	<true/>
	<key>version</key>
	<string>144.0.7559.97</string>
</dict>
</plist>
```
In this pkginfo, we see the "installer_type" is "copy_from_dmg", which means that Munki will install the software by copying one or more items from the disk image. The items to be copied are defined in the "items_to_copy" array.

In this "items_to_copy" array, we can see that `munkiimport` identified a "Google Chrome.app" at the top-level of the disk image, and made the assumption that you wanted it copied to "/Applications" (these assumptions can be modified with additional options given to `munkimport`, but most of the time this is what you want with disk images).

We can also see it created an "installs" array listing the application. Learn more about installs arrays [here](installs-array).

The "uninstall_method" is set to "remove_copied_items", which simply means Munki will remove the items it copied in the "items_to_copy" array.

Note also that `munkiimport` in this case managed to detect the "minimum_os_version".

Once the item is imported, you'd use the same techniques used for "Zoom" above to test the install and removal. In this case, there was a previous (older) version already in the repo. If Munki could install and remove that item, it's likely it can do the same with the new item, as it's using the same installation method.

### More complex examples

- [Customizing package installation choices](ChoiceChangesXML)
- [Customizing installation via Pre and PostInstall Scripts](Pre-and-Postinstall-Scripts)
- [Vendor Installer Applications](Handling-Vendor-Installer-Apps)