_Details on using Managed Preferences to configure Munki clients._

### Introduction

The Munki tools support configuration profile management of the Munki configuration. 

> [!NOTE]
> `managedsoftwareupdate` has a `--show-config` option, which will print Munki's current configuration. This can be helpful when troubleshooting the potentially confusing interaction between different preference levels and managed preferences.

### Details

Since Munki preferences are not user-level preferences, it probably makes the most sense to manage with a Device Profile when using Configuration Profiles.

**Do not** manage the following preferences, or you may see unexpected/undesired behavior:
- InstalledApplePackagesChecksum
- LastAppleSoftwareUpdateCheck
- LastCheckDate
- LastCheckResult
- LastNotifiedDate
- OldestUpdateDays
- PendingUpdateCount

(Note this is not guaranteed to be an exhaustive list. The safest approach always is to manage only those preferences you absolutely need to manage.)

ManagedInstalls keys defined as Managed Preferences take precedence over the same key defined in /var/root/Library/Preferences/ManagedInstalls.plist and /Library/Preferences/ManagedInstalls.plist.
