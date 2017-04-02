### What is this?

These are development notes for work on adding "native" support for using `startosinstall` to install macOS upgrades.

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

A macOS installer that is a pending update will be installed after all other items in managed_installs. It's automatically considered an apple_item, so Apple software updates will not be checked for or installed in the same  session.

As with other Munki items that require a restart after install, Managed Software Center will trigger a logout before starting the install session. All other pending managed_installs will be installed first; the macOS upgrade will be started last. If `startosinstall` completes successfully, it will trigger a reboot. Munki will exit without running any postflight scripts.

Before the reboot, however, Munki will create the `/Users/Shared/.com.googlecode.munki.checkandinstallatstartup` file, which will cause Munki to enter "bootstrapping mode" after the OS upgrade is complete.

Nothing prevents you from defining other Munki items as 'update_for' a `startosinstall` item, but such items will _not_ be installed during the same session in which the macOS upgrade is started; instead they will be evaluated (and possibly installed) during the "bootstrapping mode" after the OS upgrade is complete.

### Things we don't know yet

- What OS versions are supported for running `startosinstall`
- Which "Install macOS/OS X" applications actually work with this implementation
- How we might handle FileVault authenticate restarts (since `startosinstall` triggers the reboot, it looks difficult to trigger an auth restart, even if we had access to the correct credentials.

### Other work to be done

- Localization of the new messages that appear when installing macOS