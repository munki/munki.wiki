_Details on Munki's preferences_

### Introduction

Munki stores its configuration info in the "ManagedInstalls" preferences domain. By default, this info is stored in /Library/Preferences/ManagedInstalls.plist, but you can also use MCX, configuration profiles, or /private/var/root/Library/Preferences/ManagedInstalls.plist, or a combination of these locations with the normal defaults precedence:

- MCX/Configuration profiles
- /private/var/root/Library/Preferences/ByHost/ManagedInstalls.XXXXXX.plist
- /private/var/root/Library/Preferences/ManagedInstalls.plist
- /Library/Preferences/ManagedInstalls.plist

> [!NOTE]
> `managedsoftwareupdate` has a `--show-config` option, which will print Munki's current configuration. This can be helpful when troubleshooting the potentially confusing interaction between different preference levels and managed preferences.

### Details

Here's a sample /Library/Preferences/ManagedInstalls.plist:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple Computer//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>ClientIdentifier</key>
    <string>arbitrary_name</string>
    <key>SoftwareRepoURL</key>
    <string>http://munkiwebserver/repo</string>
    <key>LoggingLevel</key>
    <integer>1</integer>
    <key>DaysBetweenNotifications</key>
    <integer>1</integer>
</dict>
</plist>
```

#### Supported ManagedInstalls Keys

_(Scroll the table horizontally to see all columns -- GitHub's default view tends to hide the last column, which contains a description of the key.)_

| Key | Type | Default | Description |
| --- | -------- | ------- | ----------- |
| AdditionalHttpHeaders | array | (empty) | This key provides the ability to specify custom HTTP headers to be sent with all HTTP requests. AdditionalHttpHeaders must be an array of strings with valid HTTP header format.|
| AggressiveUpdateNotificationDays| integer | 14 | Munki 5's more aggressive update behaviors begin when one or more updates have been pending for more than 14 days by default. Set it to 0 to never trigger the aggressive behavior.|
| AppleSoftwareUpdatesIncludeMajorOSUpdates | boolean | false | If true (and InstallAppleSoftwareUpdates is true), include Major OS updates when displaying/notifying about Apple updates. |
| AppleSoftwareUpdatesOnly | boolean | false | If true, only check for/install updates from an Apple Software Update server. No Munki repository is needed or used. No longer really useful in Munki 7+. |
| AllowLowDataOverride | boolean | true | When true, Managed Software Center lets users choose **Download anyway** for an item deferred on a low-data connection. When false, no user override is offered. |
| CatalogURL | string | `<SoftwareRepoURL>`/catalogs | Base URL for Munki catalogs. Useful if your catalogs are served from a different server than your packages or manifests.|
| ClientCertificateAcceptableCAs | array of strings | (empty) | Acceptable client certificate issuing CA distinguished names. Meant to be used when a server does not advertise CA names. Values must use RFC 4514-style distinguished names like `CN=Munki Client CA,O=ExampleOrg`. Requires `UseClientCertificate` to be true. New in Munki 7.3. |
| ClientCertificatePath | string | /Library/Managed Installs/certs/[munki.pem\|client.pem\|cert.pem] | Absolute path to a client certificate. There are 3 defaults for this key. Concatenated cert/key PEM file accepted.|
| ClientIdentifier | string | See [[Default Manifest Resolution]] | Identifier for Munki client. Usually is the same as a manifest name on the Munki server. If this is empty or undefined, Munki will attempt the following identifiers, in order: fully-qualified hostname, "short" hostname, serial number and finally, "site_default" |
| ClientKeyPath | string | (empty) | Absolute path to a client private key.|
| ClientResourcesFilename | string | manifest name.zip or site_default.zip | Specific filename to use when requesting custom client resources.|
| ClientResourceURL | string | `<SoftwareRepoURL>`/client_resources | Base URL for custom client resources for Managed Software Center. Useful if your resources are served from a different server or different directory than the default.|
| CustomSidebarItems | array of dicts | (empty) | New in Munki 7. See [[Customizing Managed Software Center sidebar]]. |
| DaysBetweenNotifications | integer | 1 | Number of days between user notifications from Managed Software Center. Set to 0 to have Managed Software Center notify every time a background check runs if there are available updates.|
| DeployPercentOverride | integer | None | Munki 7.5 and later. A number from 1 to 100 that replaces this machine's deploy percent for every item. 1 puts the machine in the first group of every deployment, and 100 in the last. See [[Deployment]] |
| DownloadRetries | Integer | 0 | Number of times to retry a failed download. Valid values are 0-10. |
| DownloadRetrySleepSeconds | Integer | 10 | How many seconds to wait between retries. Valid values are 1-30. |
| FollowHTTPRedirects | string | none | Defines whether Munki will follow all, some or no redirects from the web server. See [FollowHTTPRedirects](#followhttpredirects) |
| HelpURL | string | none | If defined, a URL to open/display when the user selects "Managed Software Center Help" from Managed Software Center's Help menu.|
| IconURL | string | `<SoftwareRepoURL>`/icons | Base URL for product icons. Useful if your icons are served from a different server or different directory than the default.|
| IgnoreMiddleware | boolean | false | If true, Munki will ignore installed middleware. Useful for when moving away from middleware. |
| IgnoreSystemProxies | boolean | false | If true, HTTP and/or HTTPS proxies set system-wide will be ignored, connections will be made directly.|
| InstallAppleSoftwareUpdates | boolean | false | Prior to Munki 7, this would control whether or Munki would notify about and install Apple updates. With Munki 7, only notifications occur -- there is no attempt to install. |
| InstallRequiresLogout | boolean | false | If true, Managed Software Center will require a logout for all installs or removals.|
| LocalOnlyManifest | string | (empty) | Defines the name of your LocalOnlyManifest. Setting this activates the feature. Unsetting it means Munki will remove the file on the next run. See [[LocalOnlyManifest]] |
| LogFile | string | /Library/Managed Installs/Logs/ManagedSoftwareUpdate.log | Primary log is written to this file. Other logs are written into the same directory as this file.|
| LoggingLevel | integer | 1 | Higher values cause more detail to be written to the primary log.|
| LogToSyslog | boolean | false | If true, log to syslog in addition to ManagedSoftwareUpdate.log.|
| ManagedInstallDir | string | /Library/Managed Installs | Folder where Munki keeps its data on the client.|
| ManifestURL | string | `<SoftwareRepoURL>`/manifests | Base URL for Munki manifests. Useful if your manifests are served from a different server than your catalogs or packages.|
| MaxSizeOverLowDataConnection | integer | -1 | Per-item installer-size threshold, in KB, for deferring auto/default downloads on a low-data connection. `-1` disables low-data deferral. `0` defers items with a positive `installer_item_size`. A positive value defers items whose `installer_item_size` exceeds the threshold. `download_on_low_data` can override the threshold for an item. |
| MSCAllowNotificationWindow | Boolean | false | If true, users can open the Managed Software Center settings window to specify allowed time windows for notifications. See [[Allowed notification windows]]|
| MSCAllowedNotificationWindowStart | Integer | 0 | (0-23) The earliest hour that can be selected for allowed notifications |
| MSCAllowedNotificationWindowEnd | Integer | 24 | (0-24) Only hours earlier than this can be selected (non-inclusive) |
| MSCOfferToQuitBlockingApps | Boolean | false | If true, if there are any running blocking_applications for pending updates, a sheet will be displayed allowing the user to direct Managed Software Center to attempt to quit the blocking applications. See [[Assisted Quit of Blocking Applications]] |
| MSCOfferToForceQuitBlockingApps | Boolean | false | If this (and MSCOfferToQuitBlockingApps) is true, if a "polite" attempt to quit an application fails, a button to force quit the application will be displayed. If false or undefined, a message telling the user to manually quit the app is displayed instead. |
| MSCOfferToUpdateOthers | Boolean | false | If there is a mix of pending updates, some of which are blocked by open applications, and some that are not, and this preference is true (and so is MSCOfferToQuitBlockingApps), a button will be shown to allow users to proceed with updating the non-blocked updates. |
| MSUDebugLogEnabled | boolean | false | Debug logging for Managed Software Center. See [[Managed Software Center Logging]] |
| MSULogEnabled | boolean | false | Log user actions in the GUI. See [[Managed Software Center Logging]] |
| PackageURL | string | `<SoftwareRepoURL>`/pkgs | Base URL for Munki pkgs. Useful if your packages are served from a different server than your catalogs or manifests.|
| PackageVerificationMode | string | hash | Controls how Munki verifies the integrity of downloaded packages. Possible values are: *none*: No integrity check is performed. *hash*: Integrity check is performed if package info contains checksum information. *hash_strict*: Integrity check is performed, and fails if package info does not contain checksum information.|
| PerformAuthRestarts | boolean | false | If true, Munki will attempt to perform a filevault auth restart. See [[Authorized-Restarts]].|
| RecoveryKeyFile | string | none | Absolute path to a plist file containing filevault credentials in key/value format. Used to perform auth restarts. See [[Authorized-Restarts]].|
| ShowOptionalInstallsForHigherOSVersions | boolean | false | If true, Managed Software Center.app will show optional installs and updates that apply to macOS versions higher than the currently installed version.|
| SoftwareRepoCACertificate | string | /Library/Managed Installs/certs/ca.pem | Absolute path to your CA Certificate.|
| SoftwareRepoCAPath | string | (empty) | Path to the directory that stores your CA certificate(s). See the curl man page for more details on this parameter.|
| SoftwareRepoURL | string | See [[Default Repo Detection]] | Base URL for Munki repository|
| SuppressAutoInstall | boolean | false | If true, Munki will not automatically install or remove items.|
| SuppressLoginwindowInstall | boolean | false | If true, Munki will not install items while idle at the loginwindow except for those marked for unattended_install or unattended_uninstall. |
| SuppressStopButtonOnInstall | boolean | false | If true, Managed Software Center will hide the stop button while installing or removing software, preventing users from interrupting the install.|
| SuppressUserNotification | boolean | false | If true, Managed Software Center will never notify the user of available updates. Managed Software Center can still be manually invoked to discover and install updates.|
| UnattendedAppleUpdates | boolean | false | (Does nothing useful in Munki 7+) If true, updates that declare no "must-close" applications, or have one or more "must-close" applications, none of which is running, and do not require a logout or restart will be installed as part of a normal periodic background run without notifying the user. |
| UseClientCertificate | boolean | false | If true, use an SSL client certificate when communicating with the Munki server. Requires an https:// URL for the Munki repo. See ClientCertificatePath for details.|
| UseClientCertificateCNAsClientIdentifier | boolean | false | If true, use the CN of the client certificate as the Client Identifier.Used in combination with the UseClientCertificate key.|
| UseNotificationCenterDays | integer | 3 | Number of days Notification Center notifications should be used before switching to launching Managed Software Center. See [[Notification Center Support]].|

#### Additional Notes

##### LogFile

Munki normally writes its logs to /Library/Managed Installs/Logs/, with the main log written to ManagedSoftwareUpdate.log in that directory. Other logs are named "Install.log", "errors.log", and "warnings.log".  If you'd like the logs to be written somewhere else (for example /var/log or /Library/Logs), set LogFile to the desired pathname of the main log:

`sudo defaults write /Library/Preferences/ManagedInstalls LogFile "/var/log/munki/managedsoftwareupdate.log"`

The other logs will be written to the same directory.

##### InstallAppleSoftwareUpdates

If this key is present and set to True, Munki will call softwareupdate and attempt to install Apple Software Updates.

##### SoftwareUpdateServerURL

This key can be used to point to an internal Apple Software Update server.

##### SuppressUserNotification

This key (when present and value is set to True) causes Munki to never notify users of available updates. This might be useful in a lab environment, where you'd like updates to be applied only when no-one is logged in and the machine is at the login window.

##### SuppressAutoInstall

Normally, Munki automatically installs and removes software if there are changes needed and that machine is at the loginwindow with no users logged in. If you have a need to do updates always and only with the consent of the user, including packages configured with unattended_install and unattended_uninstall, setting SuppressAutoInstall to True prevents Munki from automatically installing updates and processing removals.

##### SuppressLoginwindowInstall

(Added in version 0.8.4.1696.0) If this preference is set to true, Munki will not install updates when idle at the loginwindow, with the exception of updates marked for unattended_install or unattended_uninstall.

##### ShowRemovalDetail

By default, Managed Software Update.app suppresses detail on what will be removed, instead showing a simple "Software removals" entry in the list. If you'd like Managed Software Update.app to show specific detail about what will be removed, set ShowRemovalDetail to True. This key has no effect on /usr/local/munki/managedsoftwareupdate, which always shows all detail.

##### InstallRequiresLogout

Managed Software Center.app enforces a logout before it installs or removes software only if one or more items to be installed/removed requires a logout or restart. You can force a logout for all updates by setting InstallRequiresLogout to True. This key has no effect on running /usr/local/munki/managedsoftwareupdate from the command-line.

##### AdditionalHttpHeaders

This key provides the ability to specify custom HTTP headers to be sent with all HTTP/HTTPS requests. AdditionalHttpHeaders must be an array of strings with valid HTTP header format. For example:

```xml
<key>AdditionalHttpHeaders</key>
<array>
    <string>Key-With-Optional-Dashes: Foo Value</string>
    <string>another-custom-header: bar value</string>
</array>
```

One could use this to obtain a cookie in a preflight script and update ManagedInstalls.plist with the appropriate header.  However, it is recommended that you use Secure Config for sensitive data (i.e. cookie) since ManagedInstalls.plist is world-readable.

##### ClientCertificateAcceptableCAs

Some TLS servers request a client certificate but do not send a list of acceptable certificate-issuing authorities in their TLS CertificateRequest. In that case, Munki cannot select a matching keychain identity unless `ClientCertificateAcceptableCAs` is configured. This occurs with Google Cloud external HTTPS load balancers and may occur with other load balancers or TLS servers.

Set this preference to an array of the client certificate issuing CA distinguished names. Each value must be an RFC 4514-style distinguished name. To get the distinguished name for the CA that issued the client certificate run: `openssl x509 -in client-ca.pem -noout -subject -nameopt RFC2253 | sed 's/^subject=//'`

```xml
<key>ClientCertificateAcceptableCAs</key>
<array>
    <string>CN=Munki Client CA,O=ExampleOrg</string>
</array>
```

The configured CA names are added to any names advertised by the server. This allows the same client configuration to work with both a server that advertises acceptable CAs and one that does not.

##### FollowHTTPRedirects

By default, Munki will not follow redirects that are returned by the web server. The `FollowHTTPRedirects` preference defines whether Munki should follow all redirects or only redirect to HTTPS URLs. The possible values for `FollowHTTPRedirects` are:

* ``none`` - This is the default and is the same as Munki's original behaviour. No redirects are followed.
* ``https`` - Only redirects to URLs using HTTPS are followed. Redirects to HTTP URLs are not followed.
* ``all`` - Redirects to both HTTP and HTTPS URLs are followed.

#### Secure Configuration

If there are parts of your Munki configuration you consider sensitive information (for example, repo authentication information, special HTTP headers, or even the Munki repo URLs), instead of storing those preferences in the world-readable `/Library/Preferences/ManagedInstalls.plist` file, you can use a more secure location for some Munki preferences: `/var/root/Library/Preferences/ManagedInstalls.plist`.

Use of this alternate preferences location is completely optional. If you do decide to use it, make sure you fully understand the implications.

Munki uses Apple's `defaults` mechanism to store and access its preferences. Since the core Munki tools run as root, they can access preferences from this file: `/private/var/root/Library/Preferences/ManagedInstalls.plist` as well as the "normal" `/Library/Preferences/ManagedInstalls.plist` file.

Non-admin users of machines managed by Munki will not be able to access or read the contents of `/private/var/root/Library/Preferences/ManagedInstalls.plist`, so this provides some additional security for possibly sensitive preference values.

**Note**: preferences defined in `/var/root/Library/Preferences/ManagedInstalls.plist` have a higher precedence than those defined `/Library/Preferences/ManagedInstalls.plist`, so any preferences set here will override preferences defined in `/Library/Preferences/ManagedInstalls.plist`! This might confuse you or other admins who think only to look in `/Library/Preferences/ManagedInstalls.plist` and forget that some preferences are also defined in `/private/var/root/Library/Preferences/ManagedInstalls.plist`.

With Munki 3.1 or later you can use `sudo managedsoftwareupdate --show-config` to show the effective preferences configuration, no matter where the preferences are defined (/Library/Preferences/ManagedPreferences.plist, /private/var/root/Library/Preferences/ManagedInstalls.plist, or managed preferences).

**VERY IMPORTANT NOTE**: the following preferences are **required** to be defined in `/Library/Preferences/ManagedInstalls.plist` (or set via MCX or configuration profile), as the GUI portion of Munki runs as the logged in user, not root. **Do not** place them in `/var/root/Library/Preferences/ManagedInstalls.plist`, or you may encounter unexpected behavior from Managed Software Center.app, since it can't read the contents of `/var/root/Library/Preferences/ManagedInstalls.plist`:

- AppleSoftwareUpdatesOnly
- HelpURL
- InstallAppleSoftwareUpdates
- InstallRequiresLogout
- ManagedInstallDir
- MSCAllowNotificationWindow
- MSCAllowedNotificationWindowStart
- MSCAllowedNotificationWindowEnd
- MSCOfferToQuitBlockingApps
- MSCOfferToForceQuitBlockingApps
- MSCOfferToUpdateOthers
- MSUDebugLogEnabled
- MSULogEnabled

### Editing Munki's preferences

Do not use a text editor or plist editor to edit preferences located at /Library/Preferences/ManagedInstalls.plist or the equivalent files in /var/root/Library/Preferences.  Editing macOS preferences in this way is likely to lead to unexpected or unwanted results, as your changes may be ignored by macOS's preference caching. Instead, if you must manually change the values of one or more Munki preference, use the `defaults` command. This is not unique to Munki -- the same recommendations apply to changing any macOS preference.

If you script the setting of Munki preferences, do not use `PlistBuddy` or any tool designed to manipulate plists, for the same reasons as above. Instead use the `defaults` tool or call the CFPreferences methods in CoreFoundation. (https://developer.apple.com/documentation/corefoundation/preferences_utilities?language=objc)

The other supported way to set and manage Munki's preferences is to use configuration profiles. Be aware that Munki preferences managed via configuration profiles do not result in the values stored in /Library/Preferences/ManagedInstalls.plist or the equivalent files in /var/root/Library/Preferences changing. This is normal, expected behavior for macOS managed preferences.

#### Using the `defaults` command

If you use the `/usr/bin/defaults` command to set values for keys in ManagedInstalls.plist, remember that values default to the "string" type. If you are writing a boolean, integer, or array value, be sure to add the appropriate type flag. For example:

`defaults write /Library/Preferences/ManagedInstalls SuppressAutoInstall -bool false`

See `man defaults` for a complete list of type flags.