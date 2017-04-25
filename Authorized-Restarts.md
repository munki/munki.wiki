_Support for authorized restarts of FileVault 2 volumes_

> Note:
> This page documents functionality that will be included in a future release
> of Munki. To use/experiment with this functionality you may need to build
> and install Munki from source code.
>### Important note
>
>This is a new feature added [here.](https://github.com/munki/munki/commit/5ae397eee4e7ce3023deccc9452ec4969984cd26) -- It is not yet in an official release.
> It is likely that the first official release containing this functionality will be Munki 3.

## Introduction

Munki 3 will add the ability to perform Filevault 2 Authorized Restarts. If all the below requirements are met Munki will attempt to perform an authrestart instead of a normal restart. This restarts the system, bypassing the initial unlock. This is especially useful for when doing full OS upgrades, as the actual OS install does not happen until after an initial reboot.

## Requirements 

### Munki

In order for Munki to perform an authorized restart it needs to have the following [[Preferences]] configured.

#### PerformAuthRestarts (boolean)

The `PerformAuthRestarts` preference key must be set to a boolean value of True. This key defaults to False -- Munki admins must opt into Authorized Restarts since there may be some security implications.

#### RecoveryKeyFile (string) (optional)

The `RecoveryKeyFile` preference key may be set to the path of a plist file that contains the credentials used to perform an authrestart. e.g. `/var/root/restart.plist` This plist file should contain a key `RecoveryKey` with the value set to either a personal/individual recovery key or the password of an authorized user enabled in FileVault. An example of the file is below.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>RecoveryKey</key>
	<string>password</string>
</dict>
</plist>
```

If a RecoveryKeyFile is not specified, or is specified and the file does not exist or is in the wrong format, Managed Software Center will prompt for a password if:
- Pending updates require a restart.
- The current user is in the list of FileVault authorized users.

### OS/Hardware Requirements

Not all versions of macOS and not all hardware types are capable of performing authrestarts. Munki uses `fdesetup` to check to make sure the machine meets the necessary criteria as well as for the restart.

##### isactive

Munki will check to make sure FileVault is active (on). If FileVault isn't on you probably don't need to be performing an authorized restart. This is checked by running `/usr/bin/fdesetup isactive`
 
##### supportsauthrestart

The authorized restart ability works on 10.8(+) and must also have supported hardware. This is checked by running `/usr/bin/fdesetup supportsauthrestart`.

## WARNING!

If you decide to use a RecoveryKeyFile, note that leaving a recovery key or password on disk may pose an additional security risk. The use of this feature is up to the discretion of the admin.

-----
#### Implementation notes for auth restarts with user-provided password

![](https://github.com/munki/munki/wiki/images/auth_restart_dialog.png)

Munki 3 (as of https://github.com/munki/munki/commit/98a489298536e24048244ca51d72f4c8c0fdb084) adds a new `authrestartd` daemon. MSC.app uses UNIX/POSIX sockets to communicate with the daemon, which can run `fdesetup` commands as root, and allow MSC.app to tell if FileVault is on, if authrestart is supported, and if the current user is in the list of FileVault users. After asking for and getting a password from the user, MSC.app communicates again with the `authrestartd` daemon and sends it the password, which the daemon stores in memory. Soon after, MSC.app triggers a logout.

When the loginwindow loads, a launchd job causes `/usr/local/munki/managedsoftwareupdate` to run and install pending updates. After the install, if a restart is required, `managedsoftwareupdate` uses UNIX/POSIX sockets to communicate with `authrestartd` and asks authrestartd to perform the restart.

`authrestartd`, running as root, uses the password it has in memory to perform an authrestart if possible, falling back to a normal restart.

The user password is never written to disk, and is only stored in memory by `authrestartd`. `authrestartd` does not ever communicate the stored password to any process other than `fdesetup`.

#### Localization notes
See [[Munki 3 Localization needs]]