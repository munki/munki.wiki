# Introduction

Changes introduced in Munki 4.2

# Contents

* [Manual Apple Updates](#manual-apple-updates)
* [force_install_after_date for Apple Updates](#force_install_after_date-for-apple-updates)
* [Additional update encouragement](#additional-update-encouragement)
* [More aggressive update notifications](#more-aggressive-update-notifications)
* [AggressiveUpdateNotificationDays preference](#aggressiveupdatenotificationdays-preference)
* [Additional changes](#additional-changes)
* [Configuration profile notes](#configuration-profile-notes)

# Detail

## Manual Apple Updates

Apple's `softwareupdate` tool, which Munki uses to install Apple software updates, has become increasingly unreliable at the task of installing macOS updates and Security Updates. This mostly affects Macs with T2 chips, though it's not completely clear if the problems are limited to those models. Some of the observed issues include but are not limited to these:

* After an attempted install of a macOS update or Security Update, the Mac boots into "Boot Recovery Utility", requiring manual intervention to get the machine to start up in macOS.

* Installing/preparing the macOS update or Security Update hangs indefinitely.

These issues do not seem to occur if you use the System Preferences Software Update pane to install these updates.

In Munki 4.2, Munki will no longer attempt to install macOS updates or Security Updates for macOS Mojave or later. Managed Software Center will direct users to use the System Preferences Software Update pane to install these updates.

More specifically, on macOS Mojave and later, Munki will not install Apple software updates that require a restart. Other Apple software updates will be handled as they have been in previous Munki releases.

Here's an example of Managed Software Center displaying a set of updates including a macOS update:

![](https://github.com/munki/munki/wiki/images/munki4.2-1.png)

If the user clicks "Update All", he or she is presented with this alert, directing the user to install the macOS update using the System Preferences Software Update pane:

![](https://github.com/munki/munki/wiki/images/munki4.2-2.png)

If he or she clicks "Install now", Managed Software Center attempts to launch System Preferences and display the Software Update pane. It's up to the user to follow through and actually install any pending Apple updates.

This, of course, requires that the user is actually able to install the updates. By default in recent macOS releases, even non-admins can install Apple updates using the Software Update pane, but this ability can be restricted with configuration profiles. See [Configuration profile notes](#configuration-profile-notes) for additional information.

If the user is unable to install the updates (because he or she is not an admin user, and a configuration profile that restrict these installs is present), a different alert is presented:

![](https://github.com/munki/munki/wiki/images/munki4.2-3.png)

If the user clicks "Skip these updates", any Apple updates that require a restart are removed from the list of pending updates:

![](https://github.com/munki/munki/wiki/images/munki4.2-4.png)

## force_install_after_date for Apple Updates

Since we are no longer using `softwareupdate` to install Apple updates that require a restart on macOS Mojave and later, any Apple update metadata-provided `force_install_after_date` info will be ignored on macOS Mojave and later.

## Additional update encouragement

Since successful installation of Apple updates that require a restart now is much more dependent on user cooperation, Managed Software Center now provides additional "encouragement" and cues intended to help guide the user to do the right thing. Updates that have been pending for more than two days now have an additional label showing how long they've ben pending. Additional text may also appear near the top of this view. An example:

![](https://github.com/munki/munki/wiki/images/munki4.2-5.png)

If a user simply attempts to quit when in this state, they are prompted to install the Apple updates. If they elect to skip them (or cannot install them because of configuration profiles), the Apple updates are removed from view:

![](https://github.com/munki/munki/wiki/images/munki4.2-6.png)

If there are pending updates even older (the default age is 14 days), if the user attempts to quit, they are notified yet again:

![](https://github.com/munki/munki/wiki/images/munki4.2-7.png)

Note that the Quit button is disabled. After a five-second delay, it is enabled again:

![](https://github.com/munki/munki/wiki/images/munki4.2-8.png)

## More aggressive update notifications

If one or more updates has been pending for a long time (again, the default is 14 days), when managedsoftwareupdate triggers Managed Software Center to notify about pending updates, the app will switch to a mode that makes it difficult to ignore.

![](https://github.com/munki/munki/wiki/images/munki4.2-9.png)

In this mode, access to the Command-Tab task switcher and Dock is removed, the ability to click other applications to switch to them is blocked; force-quit is blocked, and several other items in the Apple menu are disabled. The user is highly encouraged to interact with Managd Software Center.app. The rest of the behavior is as described in  [Additional update encouragement](#additional-update-encouragement).

## AggressiveUpdateNotificationDays preference

The more aggressive update behaviors by default begin when one or more updates have been pending for more than 14 days. Munki admins can control this behavior by setting the new AggressiveUpdateNotificationDays preference. This should be an integer representing the number of days after which pending updates should trigger the more aggressive behavior. Set it to 0 to never trigger the aggressive behavior.

## Additional changes

* When mounting a disk image prior to an install, Apple's diskimage checksum verification is skipped. Since Munki already does its own checksum verification to ensure the local copy of the file matches that on the server, this speeds up installs without significantly affecting safety/security.

* When installing a major macOS upgrade, `managedsoftwareupdate` now checks for an undocumented nvram variable in an attempt to determine if a BridgeOS update has been staged. If the variable is present and appears to be valid, a shutdown is performed instead of a restart after the macOS upgrade has been staged.

* When the munkitools_app package is installed, preflight and postflight scripts quit and relaunch Managed Software Center.app if needed.

## Configuration profile notes

It is possible to use a configuration profile to block the install of Apple updates by non-admins. If your organization does this, once you migrate to Munki 4.2, your non-admin users may have no way to install Apple updates that require a restart.

There are two preference domains and keys that affect this functionality:

| Preference domain        | Preference key                                    | Type    |
|--------------------------|---------------------------------------------------|---------|
| com.apple.SoftwareUpdate | restrict-software-update-require-admin-to-install | Boolean |
| com.apple.appstore       | restrict-store-require-admin-to-install           | Boolean |

If either is set to true, non-admins will not be able to install Apple updates, nor will they be able to install software from the App Store. Not managing these, or setting them to false, allows non-admins to install from both sources. (Yes, despite the two different preference domains and the names of the keys, these keys appear to function identically and affect both Software Update installs _and_ App Store installs. File bugs with Apple if you think this behavior should change.)

See also:  
https://developer.apple.com/documentation/devicemanagement/appstore  
https://developer.apple.com/documentation/devicemanagement/softwareupdate