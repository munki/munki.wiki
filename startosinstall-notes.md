_Built-in support for the import and use of macOS Installer applications to perform macOS upgrades_

>Note: This page documents functionality that will be included in a future release of Munki. To use/experiment with this functionality you may need to build and install Munki from source code.
>
>This functionality is a work-in-progress and may change dramatically before release. Do not use this in production yet.

### What is this?

These are development notes for work on adding "native" support for using the `startosinstall` tool – included inside the macOS installer application since 10.11 – to install macOS upgrades.

This feature is planned to be part of Munki 3 depending on the results of testing and feedback.

### Rationale

10.12.4 dealt a serious blow to the [`createOSXinstallPkg` toolset](https://github.com/munki/createOSXinstallPkg): Apple changes make it now impossible to include additional packages as part of the install. Additionally, they changed the location and functionality of `brtool`, a tool used to set up the macOS install boot on CoreStorage volumes. It's possible that with time and effort, we'll get `createOSXinstallPkg` working again under 10.12.4, but it appears that the ability to add additional packages is lost forever.

In addition, if one examines the contents of the `/macOS Install Data` folder after a `createOSXinstallPkg` package completes preparation for a macOS install, and compares that to the contents of the `/macOS Install Data` folder after `startosinstall` completes preparation for a macOS install, it's clear that `createOSXinstallPkg` does not set things up the same way -- that over time, Apple has changed details of the set up process, and `createOSXinstallPkg` has not kept pace.

Given the breakage and the pace of change, it seems prudent to focus efforts on a mechanism that is at least somewhat-Apple supported, even if it provides less flexibility and functionality than `createOSXinstallPkg` did.

### Code location

Code with `startosinstall` support is in the [Munki3 branch](https://github.com/munki/munki/tree/Munki3).  
`./code/tools/make_munki_mpkg_from_git.sh -b Munki3` to build an installer package.  
Pre-built packages may be found here: https://munkibuilds.org/_branches/Munki3/

### How to test

I recommend using a VM for early testing and using snapshots to quickly roll back to pre-testing state.
Install a Munki3 package on the testing VM.

#### Importing a macOS installer

`munkiimport`, `makepkginfo`, and `iconimporter` now have support for macOS installers.

Use `munkiimport /Applications/Install macOS Sierra.app` to wrap the installer in a disk image and import it into your Munki repo. You may also import an existing diskimage containing a copy of "Install macOS Sierra.app".

Add the item to a manifest as you would any other Munki item.

### Implementation notes

You don't need to add installs items or receipts to the pkginfo item for an imported Install macOS Sierra.app. Munki knows how to tell if the target Mac already has the same major.minor (or a higher major.minor) version installed.

In the vein of https://github.com/munki/munki/wiki/How-Munki-Decides-What-Needs-To-Be-Installed -- Munki simply checks the major.minor OS version. If your `startosinstall` item installs 10.12.4, any version of macOS 10.12 is enough to satisfy Munki. This prevents Munki from offering a 45-minute install of 10.12.4 to machines running 10.12-10.12.3 and "masking" a softwareupdate Delta/Combo Update to 10.12.4. (This also matches the behavior you would get when using a package built with `createosxinstallpkg` and this installs array: https://github.com/munki/munki/wiki/Installing-OS-X#sierra)

A macOS installer that is a pending update will be installed after all other items in managed_installs. It's automatically considered an apple_item, so Apple software updates will not be checked for or installed in the same  session.

As with other Munki items that require a restart after install, Managed Software Center will trigger a logout before starting the install session. All other pending managed_installs will be installed first; the macOS upgrade will be started last. If `startosinstall` completes successfully, it will trigger a reboot. Munki will exit after doing a subset of the actions it normally does at the end of a Munki run. Currently that includes running a postflight script (if one exists) with a special runtype of "startosinstall".

Before the reboot, however, Munki will create the `/Users/Shared/.com.googlecode.munki.checkandinstallatstartup` file, which will cause Munki to enter "bootstrapping mode" after the OS upgrade is complete.

Nothing prevents you from defining other Munki items as 'update_for' a `startosinstall` item, but such items will _not_ be installed during the same session in which the macOS upgrade is started; instead they will be re-evaluated (and possibly installed) during the "bootstrapping mode" after the OS upgrade is complete.

Currently only Sierra installers are supported; `startosinstall` was added in El Capitan, but the syntax and behavior is different and early testing showed that quite a lot of additional code would need to be written to attempt to get a acceptable experience and success rate with El Capitan installs. Using `createosxinstallpkg` will continue to be the recommendation for El Capitan and earlier OS installs.

#### preinstall_script and postinstall_script
Preinstall and postinstall script support has been added as of [this commit](https://github.com/munki/munki/commit/1bfe546e9139e02b8a314da0251819cfcd3effc7) -- which is post-Beta-7. Note this support is currently untested. Note that a postinstall_script will actually run after the macOS upgrade is set up, but before the OS is actually installed/upgraded. If you need a script to run after the the OS is upgraded, you'll need to use "requires" to install the script as something that runs at boot (one time only perhaps) _before_ you start the macOS update. "outset" or a similar mechanism might be a good choice for this task.

### Topics of investigation

- What OS versions are supported for running `startosinstall`?  
   - Testing by Eric Holtam, Clayton Burlison and myself seems to indicate that we should be able to successfully update to 10.12.x from 10.8-10.11. See https://docs.google.com/spreadsheets/d/19PmHyriABFeJZ2NluIDPh9BTlwJYmy_fUAI5p4P2bb0/

- Which "Install macOS/OS X" applications actually work with this implementation, especially at the loginwindow (with no active user session)?  
  - The decision has been made to support only "Install macOS Sierra.app" at this time, with the hope that the 10.13 installer will work as well (or better). "Install OS X El Capitan.app" will not be supported, and prior OS installers did not contain the `startosinstall` tool. Use the [`createOSXinstallPkg` tool](https://github.com/munki/createOSXinstallPkg) to create installer packages for older versions of OS X.

- How we might handle FileVault authenticate restarts (since `startosinstall` triggers the reboot, it looks difficult to trigger an auth restart, even if we had access to the correct credentials)?
  - **UPDATE**: Beta 5 adds support for auth restarts. See [[Authorized Restarts]]

### Other work to be done

- Localization of the new messages that appear when installing macOS.
- See [[Munki 3 Localization needs]]

----

### Addendum: Implementation alternative

I'd given some thought to a two-stage option: You'd define a "normal" `copy_from_dmg` item that simply copied the "Install macOS Foo.app' application to /Applications. A second item, which would require the first, did the actual running of `startosinstall`.

This would allow admins to "prestage" the installer: you could add the first `copy_from_dmg` to managed_installs as an unattended_install and the installer would be staged on machines in the background. You could then either add the item that started the actual install to optional_installs or add it to managed_installs at a later date. If the first item had already been installed, it would eliminate the lengthy wait for the installer to download first when a user chose to kick off the install.

Some downsides of this approach:  
- more complexity for the initial import and setup in the repo
- consuming 5GB of space on machine's startup volume for possibly a very long time before the install is triggered
- over-writing an existing "Install macOS Foo.app" the user might have downloaded themselves (and possibly a different version that was there for a specific reason).

Other issues to solve:  

- After installing macOS, the installer removes "Install macOS Sierra.app" from /Applications. When Munki next runs, if the `copy_from_dmg` item was still listed in managed_installs, Munki would re-download and re-install it. One could work around that with a custom installcheck_script, but that's additional work and complexity for the Munki admin.
- How to make an understandable workflow using `munkiimport` to help the admin create a functional two-stage (two item) OS install.

If you want to play with the idea:

- Ensure /Applications/Install macOS Sierra.app exists on the admin machine.
- Use the munkiimport in the Munki3 branch to import it into your repo.
- Use an earlier version of Munki to create and import a "normal" copy_from_dmg item from that Install macOS Sierra.app.
- Make a dmg containing a symlink pointing to /Applications/Install macOS Sierra.app.
- Replace the dmg imported in step 2 with this symlink-containing-dmg.
- Edit the corresponding pkginfo: update the installer_item_hash and installer_size, and add a requires array with a single item pointing to the "normal" copy_from_dmg item containing Install macOS Sierra.app.

If this two-stage implementation sounds useful, please start a discussion on munki-dev.