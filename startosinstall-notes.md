### What is this?

These are development notes for work on adding "native" support for using the `startosinstall` tool included inside some macOS installer applications to install macOS upgrades.

This feature might or might not be added to Munki 3 depending on the results of testing and feedback.

### Rationale

10.12.4 dealt a serious blow to the `createosxinstallpkg` toolset: Apple changes make it now impossible to include additional packages as part of the install. Additionally, they changed the location and functionality of `brtool`, a tool used to set up the macOS install boot on CoreStorage volumes. It's possible that with time and effort, we'll get `createosxinstallpkg` working again under 10.12.4, but it appears that the ability to add additional packages is lost forever.

In addition, if one examines the contents of the `/macOS Install Data` folder after a `createosxinstallpkg` package completes preparation for a macOS install, and compares that to the contents of the `/macOS Install Data` folder after `startosinstall` completes preparation for a macOS install, it's clear that `createosxinstallpkg` does not set things up the same way -- that over time, Apple has changed details of the set up process, and `createosxinstallpkg` has not kept pace.

Given the breakage and the pace of change, it seems prudent to focus efforts on a mechanism that is at least somewhat-Apple supported, even if it provides less flexibility and functionality than `createosxinstallpkg` did.

### Code location

Code is in the Munki3_macosinstall branch.  
`./code/tools/make_munki_mpkg_from_git.sh -b Munki3_macosinstall` to build an installer package.  
Pre-built packages may be found here: https://munkibuilds.org/_branches/Munki3_macosinstall/

### How to test

I recommend using a VM for early testing and using snapshots to quickly roll back to pre-testing state.
Install a Munki3_macosinstall package on the testing VM.

#### Importing a macOS installer

`munkiimport`, 'makepkginfo`, and `iconimporter` now support "Install macOS" applications.  
`munkiimport /Applications/Install macOS Sierra.app` to wrap the installer in a disk image and import it into your Munki repo.

Add the item to a manifest as you would any other Munki item.

### Implementation notes

You don't need to add installs items or receipts to the pkginfo item for an imported Install macOS.app. Munki knows how to tell if the target Mac already has the same major.minor (or a higher major.minor) version installed.

In the vein of https://github.com/munki/munki/wiki/How-Munki-Decides-What-Needs-To-Be-Installed -- Munki simply checks the major.minor OS version. If your `startosinstall` item installs 10.12.4, any version of macOS 10.12 is enough to satisfy Munki. This prevents Munki from offering a 45-minute install of 10.12.4 to machines running 10.12-10.12.3 and "masking" a softwareupdate Delta/Combo Update to 10.12.4. (This also matches the behavior you would get when using a `createosxinstallpkg` package and this installs array: https://github.com/munki/munki/wiki/Installing-OS-X#sierra)

A macOS installer that is a pending update will be installed after all other items in managed_installs. It's automatically considered an apple_item, so Apple software updates will not be checked for or installed in the same  session.

As with other Munki items that require a restart after install, Managed Software Center will trigger a logout before starting the install session. All other pending managed_installs will be installed first; the macOS upgrade will be started last. If `startosinstall` completes successfully, it will trigger a reboot. Munki will exit without running any postflight scripts.

Before the reboot, however, Munki will create the `/Users/Shared/.com.googlecode.munki.checkandinstallatstartup` file, which will cause Munki to enter "bootstrapping mode" after the OS upgrade is complete.

Nothing prevents you from defining other Munki items as 'update_for' a `startosinstall` item, but such items will _not_ be installed during the same session in which the macOS upgrade is started; instead they will be evaluated (and possibly installed) during the "bootstrapping mode" after the OS upgrade is complete.


Currently, `startosinstall` is called using some options that were added for the Sierra installer (`-rebootdelay` and `-pidtosignal`), so this will likely fail when used with a version of "Install OS X El Capitan.app" or "Install OS X Yosemite.app". Additional work will need to be done to attempt to support installers for pre-10.12 versions of the OS installer app. There might be other issues with using the pre-10.12 `startosinstall` tools with Munki.

#### Implementation alternatives

I'd given some thought to a two-step option: You'd define a "normal" `copy_from_dmg` item that simply copied the "Install macOS Foo.app' application to /Applications. A second item, which would require the first, did the actual running of `startosinstall`.

This would allow admins to "prestage" the installer: you could add the first `copy_from_dmg` to managed_installs as an unattended_install and the installer would be staged on machines in the background. You could then either add the item that started the actual install to optional_installs or add it to managed_installs at a later date. If the first item had already been installed, it would eliminate the lengthy wait for the installer to download first when a user chose to kick off the install.

Some downsides of this approach: more complexity for the initial import and setup in the repo; consuming 5GB of space on machine's startup volume for possibly a very long time before the install is triggered; over-writing an existing "Install macOS Foo.app" the user might have downloaded themselves (and possibly a different version that was there for a specific reason).

If this two-step implementation sounds useful, please start a discussion on munki-dev.

### Things we don't know yet

- What OS versions are supported for running `startosinstall`?  
  Eric Holtam has done some testing and has been generally successful updating to 10.12.4 from OS X 10.8, 10.9, 10.10, and 10.11. See https://docs.google.com/spreadsheets/d/19PmHyriABFeJZ2NluIDPh9BTlwJYmy_fUAI5p4P2bb0/

- Which "Install macOS/OS X" applications actually work with this implementation, especially at the loginwindow (with no active user session). Again, the suspicion is that this is limited to the 10.12 and later installers. Right now the code will almost certainly fail for macOS Installer applications earlier than Sierra -- can it be updated to work with older versions?   
  (`startosinstall` for Sierra added several options that the code makes use of -- it's not clear if we can get a reasonably useful set of behaviors with older versions of the OS X installer/startosinstall tool.)

- How we might handle FileVault authenticate restarts (since `startosinstall` triggers the reboot, it looks difficult to trigger an auth restart, even if we had access to the correct credentials).

### Other work to be done

- Localization of the new messages that appear when installing macOS.