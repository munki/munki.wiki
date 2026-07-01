### Introduction

As of Munki 7.1, Managed Software Center can now assist the user with quitting (and relaunching) running applications that block the install of pending updates.

This new feature is not enabled by default. Admins must set one or more preferences to enable (and configure) this new feature.

When enabled, if there are one or more applications running that block the installation of updates, a new sheet is shown that offers to help quit (and optionally relaunch) these applications:

<img width="468" height="440" alt="image" src="https://github.com/user-attachments/assets/78796a3f-0d25-4f11-a61d-ce338d4b08f4" />

In the above example, if the user then clicked the "Quit Apps and Update" button, Managed Software Center would attempt to "politely" quit the open applications. If all of the listed apps quit, Managed Software Center will proceed with the update.

If one or more applications do not quit, and the preference `MSCOfferToForceQuitBlockingApps` is false or not set, the user will be informed that they must manually quit the affected apps:

<img width="440" height="443" alt="image" src="https://github.com/user-attachments/assets/69926601-3c2e-45d1-a606-d17c62b15563" />

If the preference `MSCOfferToForceQuitBlockingApps` is set to true, the option to force quit the app is presented:

<img width="390" height="389" alt="image" src="https://github.com/user-attachments/assets/1fd5c3db-d621-477e-b27a-e99246bf51b6" />

Admins can also allow users to decide to skip updates for apps that are still running and complete the other pending updates by setting `MSCOfferToUpdateOthers` to true. This causes the dialog to display a "Skip and Update Others" button. If this preference is false or missing, this button is not displayed.

Setting `MSCOfferToUpdateOthers` to true also allows users to skip updates that require a logout or restart, installing or removing the other updates.

#### New ManagedInstalls preferences:

These preferences allow the admin to "opt-in" to the new assisted quit feature in Managed Software Center.

| Key | Type | Default | Description |
| --- | -------- | ------- | ----------- |
| MSCOfferToQuitBlockingApps | Boolean | false | If true, if there are any running blocking_applications for pending updates, a sheet will be displayed allowing the user to direct Managed Software Center to attempt to quit the blocking applications.|
| MSCOfferToForceQuitBlockingApps | Boolean | false | If this (and MSCOfferToQuitBlockingApps) is true, if a "polite" attempt to quit an application fails, a button to force quit the application will be displayed. If false or undefined, a message telling the user to manually quit the app is displayed instead. |
| MSCOfferToUpdateOthers | Boolean | false | If there is a mix of pending updates, some of which are blocked by open applications, and some that are not, and this preference is true (and so is MSCOfferToQuitBlockingApps), a button will be shown to allow users to proceed with updating the non-blocked updates. |

The preferences that control this feature must be defined either via configuration profile, or in `/Library/Preferences/ManagedInstalls.plist`. Since Managed Software Center runs as the unprivileged GUI user, it cannot read preferences stored in `/var/root/Library/Preferences`.

### Per-item customization

Admins can customize some of the behavior for specific items if needed. If it's not possible for Managed Software Center to properly quit all blocking processes before updating, you may add a key to the pkginfo for that item:
```xml
<key>blocking_applications_manual_quit_only</key>
<true/>
```
This causes Managed Software Center to display a "Manual quit required" label next to the blocking applications for this item, and Managed Software Center will not attempt to quit any of blocking applications for this item.

By default, Managed Software Center sends a "terminate" message to each of the blocking applications. If that default behavior is not appropriate/sufficient, the admin can provide a script to quit the blocking applications for the item:
```xml
<key>blocking_applications_quit_script</key>
<string>#!/bin/sh
# do something fancy to quit blocking processes
exit 0
</string>
```
It's important to note that since Managed Software Center is running this script (and not `managedsoftwareupdate`), that the script runs as the (unprivileged) GUI user, and not as root. This limits the processes it can quit/kill to those owned by the current GUI user.

#### New pkginfo keys:

These keys affect the behavior of the new assisted quit feature in Managed Software Center. They are ignored/have no effect unless `MSCOfferToQuitBlockingApps` is true.

| Key | Type | Default | Description |
| --- | -------- | ------- | ----------- |
| blocking_applications_manual_quit_only | Boolean | false | If true, Managed Software Center will not attempt to quit the blocking_applications for this item; instead they must be manually quit by the user. |
| blocking_applications_quit_script | String | <empty> | A optional script to quit open blocking applications for this item. <br>**Important**: this script runs as the current GUI user, not as root. |
