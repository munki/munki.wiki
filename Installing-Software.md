### Introduction

The most common task Munki is asked to perform is installing software. Munki has excellent support for two of primary ways third-party software is distributed for macOS: via Apple Installer packages, and via disk images. 
> [!NOTE]
> Via the App Store is yet another common distribution mechanism for software on macOS, but Munki does not support triggering installs from the App Store. See [[App Store Apps]] for some possible alternatives.)

### Simple examples

For much software distributed via Apple Installer package or disk image, importing it into Munki is fairly straightforward. You download the package or disk image from the vendor, and then use [`munkiimport`](munkiimport) to import it into your Munki repo.

#### Apple Installer pkg

Here's an example of importing Zoom:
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
You could then run `managedsoftwareupdate` or Managed Software Center.app on the test machine and verify that Zoom installs (and optionally _uninstalls_ as expected).