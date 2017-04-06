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

As of munki tools version 2.8.2.2878, munki has the ability to perform a Filevault 2 Authorized Restart. If all the below requirements are met munki will attempt to perform an authrestart instead of a normal restart. This restarts the system, bypassing the initial unlock. This is useful for when doing full OS upgrades, it allows munki to mimic the workflow similar to that of Apple's Install macOS.app.

## Requirements

All the requirements listed here must be met. If even one is not met munki will perform a normal restart. 

### munki

In order for munki to perform an authorized restart it needs to have the following [preferences] (https://github.com/munki/munki/wiki/Preferences) configured.

#### PerformAuthRestarts (boolean)

The `PerformAuthRestarts` preference key must be set to a boolean value of True.

#### RecoveryKeyFile (string)

The `RecoveryKeyFile` preference key should be set to the path of a plist file on the system that contains the credentials used to authenticate with filevault for the restart. e.g. `/var/root/restart.plist` This plist file should contain a key `RecoveryKey` with the value set to either a recovery key or the password of an authorized user enabled in filevault. An example of the file is below.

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

### system

Not all versions of macOS and not all hardware types are capable of performing authrestarts. munki uses `fdesetup` to check to make sure the machine meets the necessary criteria as well as for the restart.

##### isactive

munki will check to make sure filevault is active (on). If filevault isn't on you probably don't need to be performing an authorized restart. This is checked by running `/usr/bin/fdesetup isactive`
 
##### supportsauthrestart

The authorized restart ability works on 10.8(+) and must also have supported hardware. This is checked by running `/usr/bin/fdesetup supportsauthrestart`.

## WARNING!

Leaving a recovery key or password on disk may pose an additional security risk. The use of this feature is up to the discretion of the admin.