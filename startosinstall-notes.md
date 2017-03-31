### What is this?

These are development notes for work on adding "native" support for using `startosinstall` to install macOS upgrades.

### Code location

Code is in the Munki3_macosinstall branch, and is currently limited to a single new module, munkilib/osinstaller.py

### How to test

I recommend using a VM for early testing and using snapshots to quickly roll back to pre-testing state.

Use git to checkout the Munki3_macosinstall branch. Use `sudo -s` to operate as root, and `cd` to the `munki/code/client` directory in the cloned Git repo.

#### 10.12.4 upgrade success

Here is a successful test of starting an upgrade from 10.11.6 to 10.12.4. This was run in an active user session:

```
# python
>>> from munkilib import osinstaller
>>> osinstaller.startosinstall("/Volumes/VMware Shared Folders/Shared/macOS_10.12.4.dmg")
    Mounting disk image /Volumes/VMware Shared Folders/Shared/macOS_10.12.4.dmg
Starting macOS 10.12.4 install...
    Preparing to run macOS Installer...
	0..20..40..60..80..    Got SIGUSR1 from startosinstall
    Signaling PID: 617 that we are ready to reboot.
    Waiting to reboot for 300 seconds...
    Process signaled okay for reboot...
    System going down for install...
True
```

#### 10.12.4 upgrade failure

This time, I logged out, leaving the VM at the login window, then SSH'd into the VM and tried to start the upgrade:

```
>>> from munkilib import osinstaller
>>> osinstaller.startosinstall("/Volumes/VMware Shared Folders/Shared/macOS_10.12.4.dmg")
    Mounting disk image /Volumes/VMware Shared Folders/Shared/macOS_10.12.4.dmg
Starting macOS 10.12.4 install...
    Error: could not get authorization...
    Starting macOS install failed with return code 7...
ERROR: ------------------------------------------------------------------------------
ERROR: By using the agreetolicense option, you are agreeing that you have run this tool with the license only option and have read and agreed to the terms.
ERROR: If you do not agree, press CTRL-C and cancel this process immediately.
ERROR: Error: could not get authorization...
ERROR: ------------------------------------------------------------------------------
ERROR: Error starting macOS install: startosinstall failed with return code 7
False
```

#### 10.12.3 upgrade failure

The same code currently fails to start an upgrade to 10.12.3, even in an active user session, at least in my testing:

```
>>> from munkilib import osinstaller
>>> osinstaller.startosinstall("/Volumes/VMware Shared Folders/Shared/Install macOS 10.12.3_16D32.dmg")
    Mounting disk image /Volumes/VMware Shared Folders/Shared/Install macOS 10.12.3_16D32.dmg
Starting macOS 10.12.3 install...
    Preparing to run macOS Installer...
	0    (null)...
True
```

The process exits with a 0 return code, but the upgrade has not been set up:

```
bash-3.2# ls /macOS\ Install\ Data/
OSX_10_12_IncompatibleAppList.pkg	index.sproduct
```

(Compare this with the contents of that directory when the upgrade has been set up, and we just need to restart to begin the upgrade:)

```
bash-3.2# ls /macOS\ Install\ Data
InstallESD.dmg				OSX_10_12_IncompatibleAppList.pkg
InstallInfo.plist			brtool
Locked Files				ia.log
MacOSXInstaller.choiceChanges		index.sproduct
OSInstallAttr.plist			minstallconfig.xml
```

#### Log for failed 10.12.3 upgrade attempt

Here's the relevant bit of `/var/log/install.log` for the failed attempt:

```
Mar 30 19:32:12 Madministrators-Mac osinstallersetupd[640]: OSISChunkedDownload loaded...
Mar 30 19:32:12 Madministrators-Mac osinstallersetupd[640]: OSISAppStoreDownload loaded...
Mar 30 19:32:12 Madministrators-Mac osinstallersetupd[640]: Bundle path: /tmp/dmg.8Npnag/Install macOS Sierra.app/Contents/Frameworks/OSInstallerSetup.framework/Versions/A/Frameworks/OSInstallerSetupInternal.framework/PlugIns/OSInstallerCompatibility.bundle
Mar 30 19:32:12 Madministrators-Mac osinstallersetupd[640]: Bundle loaded
Mar 30 19:32:12 Madministrators-Mac osinstallersetupd[640]: mountDiskImageWithPath: /tmp/dmg.8Npnag/Install macOS Sierra.app/Contents/SharedSupport/InstallESD.dmg
Mar 30 19:32:12 Madministrators-Mac osinstallersetupd[640]: Checking Software Update catalog URL https://swscan.apple.com/content/catalogs/others/index-10.12-10.11-10.10-10.9-mountainlion-lion-snowleopard-leopard.merged-1.sucatalog
Mar 30 19:32:16 Madministrators-Mac osinstallersetupd[640]: Mounting disk image complete, results dict = {
	    "system-entities" =     (
	                {
	            "content-hint" = EFI;
	            "dev-entry" = "/dev/disk2s1";
	            "potentially-mountable" = 1;
	            "unmapped-content-hint" = "C12A7328-F81F-11D2-BA4B-00A0C93EC93B";
	            "volume-kind" = msdos;
	        },
	                {
	            "content-hint" = "Apple_HFS";
	            "dev-entry" = "/dev/disk2s2";
	            "mount-point" = "/Volumes/OS X Install ESD";
	            "potentially-mountable" = 1;
	            "unmapped-content-hint" = "48465300-0000-11AA-AA11-00306543ECAC";
	            "volume-kind" = hfs;
	        },
	                {
	            "content-hint" = "GUID_partition_scheme";
	            "dev-entry" = "/dev/disk2";
	            "potentially-mountable" = 0;
	            "unmapped-content-hint" = "GUID_partition_scheme";
	        }
	    );
	}
Mar 30 19:32:16 Madministrators-Mac osinstallersetupd[640]: Mount point /Volumes/OS X Install ESD
Mar 30 19:32:16 Madministrators-Mac osinstallersetupd[640]: osinstallersetupd registered client
Mar 30 19:32:16 Madministrators-Mac osinstallersetupd[640]: Helper tool loaded
Mar 30 19:32:16 Madministrators-Mac osinstallersetupd[640]: Specifier (<PKPackageSpecifier>:
	{
	    URL = "file:///Volumes/OS%20X%20Install%20ESD/Packages/BaseSystemResources.pkg";
	    authLevel = 2;
	    displayName = macOS;
	    identifier = "com.apple.pkg.BaseSystemResources";
	    options = 0;
	    version = "10.12.3.1.1.1484289417";
	}) missing reference.
Mar 30 19:32:16 Madministrators-Mac osinstallersetupd[640]: Specifier (<PKPackageSpecifier>:
	{
	    URL = "file:///Volumes/OS%20X%20Install%20ESD/Packages/Essentials.pkg";
	    authLevel = 2;
	    displayName = macOS;
	    identifier = "com.apple.pkg.Essentials";
	    options = 0;
	    version = "10.12.3.1.1.1484289417";
	}) missing reference.
Mar 30 19:32:16 Madministrators-Mac osinstallersetupd[640]: Specifier (<PKPackageSpecifier>:
	{
	    URL = "file:///Volumes/OS%20X%20Install%20ESD/Packages/OSInstall.pkg";
	    authLevel = 2;
	    displayName = macOS;
	    identifier = "com.apple.pkg.OSInstall";
	    options = 0;
	    version = "10.12.3.1";
	}) missing reference.
Mar 30 19:32:16 Madministrators-Mac osinstallersetupd[640]: Specifier (<PKPackageSpecifier>:
	{
	    URL = "file:///Volumes/OS%20X%20Install%20ESD/Packages/FirmwareUpdate.pkg";
	    authLevel = 2;
	    displayName = macOS;
	    identifier = "com.apple.pkg.FirmwareUpdate";
	    options = 0;
	    version = "10.12.3.1.1.1484289417";
	}) missing reference.
Mar 30 19:32:16 Madministrators-Mac osinstallersetupd[640]: Specifier (<PKPackageSpecifier>:
	{
	    URL = "file:///Volumes/OS%20X%20Install%20ESD/Packages/EmbeddedOSFirmware.pkg";
	    authLevel = 2;
	    displayName = macOS;
	    identifier = "com.apple.pkg.EmbeddedOSFirmware";
	    options = 0;
	    version = "10.12.3.1.1.1484289417";
	}) missing reference.
Mar 30 19:32:16 Madministrators-Mac osinstallersetupd[640]: Using product <OSISSharedSupportProduct: 0x7fe1996c3200> at distance 10
Mar 30 19:32:16 Madministrators-Mac osinstallersetupd[640]: Using product <OSISInstallMediaProduct> based on media at /Volumes/OS X Install ESD at distance 5
Mar 30 19:32:16 Madministrators-Mac osinstallersetupd[640]: Could not find package ref in any source for: com.apple.dmg.InstallESD
Mar 30 19:32:16 Madministrators-Mac osinstallersetupd[640]: No available package ref for compatibility update. Ignoring.
Mar 30 19:32:16 Madministrators-Mac osinstallersetupd[640]: Could not find package ref in any source for: com.apple.installer.info
Mar 30 19:32:16 Madministrators-Mac osinstallersetupd[640]: OSISDownloadOperation: totalEstimate=0.000000, significantDownload=0
Mar 30 19:32:16 Madministrators-Mac osinstallersetupd[640]: Operation queue started
Mar 30 19:32:16 Madministrators-Mac osishelperd[655]: Privilaged helper tool loaded.
Mar 30 19:32:16 Madministrators-Mac osinstallersetupd[640]: Using product PKSecureNetEnabledProduct <file:///macOS%20Install%20Data/> at distance 5
Mar 30 19:32:16 Madministrators-Mac osinstallersetupd[640]: Using product <OSISSoftwareUpdateCatalogProduct: 0x7fe1994ceb30> at distance 25
Mar 30 19:32:16 Madministrators-Mac osinstallersetupd[640]: Could not find package ref in any source for: com.apple.dmg.InstallESD
Mar 30 19:32:16 Madministrators-Mac osinstallersetupd[640]: Could not find package ref in any source for: com.apple.installer.info
Mar 30 19:32:16 Madministrators-Mac osinstallersetupd[640]: OSISDownloadOperation: totalEstimate=0.000000, significantDownload=0
Mar 30 19:32:16 Madministrators-Mac osinstallersetupd[640]: Could not find package ref in any source for: com.apple.dmg.InstallESD
Mar 30 19:32:16 Madministrators-Mac osinstallersetupd[640]: Could not find package ref in any source for: com.apple.installer.info
Mar 30 19:32:16 Madministrators-Mac osinstallersetupd[640]: Retrieving 1 packages (0.000 GB)
Mar 30 19:32:17 Madministrators-Mac osinstallersetupd[640]: Retrieved package com.apple.pkg.CompatibilityUpdate (http://swcdn.apple.com/content/downloads/17/04/031-83163/n8thccuwnoqetn1kyn53bheb4nb7pw3wbv/OSX_10_12_IncompatibleAppList.pkg)
Mar 30 19:32:17 Madministrators-Mac osinstallersetupd[640]: pkgdmg is missing a footer.
Mar 30 19:32:17 Madministrators-Mac osinstallersetupd[640]: pkgdmg validation has failed.
Mar 30 19:32:17 Madministrators-Mac osinstallersetupd[640]: Skipping preflighting firmware since EmbeddedOSInstall.framework doesn't exist on the boot volume
Mar 30 19:32:17 Madministrators-Mac osinstallersetupd[640]: Operation queue failed with error: Error Domain=com.apple.OSInstallerSetup.error Code=202 "The installer payload failed signature check." UserInfo={NSLocalizedDescription=The installer payload failed signature check.}
```

Nothing jumps out at me, but one of the reasons I've published these notes is to get other eyes on the issues.