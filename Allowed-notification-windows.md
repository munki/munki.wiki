## Introduction
Munki 7.2 adds a new feature: Allowed notification windows for Managed Software Center.

This new feature is disabled by default. Admins can choose to enable it, and can manage some parts of it.  
When enabled, user can open a new Settings/Preferences window to select time periods in which it is "OK" for Managed Software Center to notify about pending updates:  
<img width="684" height="132" alt="image" src="https://github.com/user-attachments/assets/49f793a4-b131-4fa6-ac33-29aec37004f3" />
<br/>In the above example, Managed Software Center will notify only between 8am and 10am, and between 4pm and 6pm.

## Admin preferences
This new feature is controlled via three new preferences in the ManagedInstalls domain:  
| Key | Type | Default | Description |
| --- | -------- | ------- | ----------- |
| MSCAllowNotificationWindow | Boolean | false | If true, users can open the Managed Software Center settings window to specify allowed time windows for notifications. |
| MSCAllowedNotificationWindowStart | Integer | 0 | (0-23) The earliest hour that can be chosen for allowed notifications |
| MSCAllowedNotificationWindowEnd | Integer | 24 | (0-24) The latest hour that can be chosen for allowed notifications |

`MSCAllowNotificationWindow` enables or disables the feature entirely.

`MSCAllowedNotificationWindowStart` and `MSCAllowedNotificationWindowEnd` can be used to force the user to pick at least one hour inside your normal business hours; preventing them from allowing MSC to only notify between 2am and 3am, for example. In the example window displayed above, `MSCAllowedNotificationWindowStart` is set to 8 and `MSCAllowedNotificationWindowEnd` is set to 18.

If you don't set `MSCAllowedNotificationWindowStart` and `MSCAllowedNotificationWindowEnd`, all 24 hours will be available to choose. Clever users might set their allowed notification time to some time entirely outside of "business hours" on the thought that then they'll never be interrupted with an update notification. Consider if that's what you'd like to allow.<br/>
<img width="684" height="132" alt="image" src="https://github.com/user-attachments/assets/8aa87469-209c-4b55-9031-7323ca65212f" />


## Additional notes
- As part of this new feature, Managed Software Center now supports a new "munki://settings" URL, which causes the settings/preferences window to be displayed. This might be useful if you want to link to the settings to help bring attention to it. (You could even add it as a custom sidebar item with this method).
- Users must select at least one hour within the managed range of hours; they cannot deselect all hours and thereby prevent MSC from notifying altogether.
- User choices are stored in the "com.googlecode.munki.ManagedSoftwareCenter" preferences domain under the key `NotificationHours`, which is an array of integers. For the above example window, the stored array is (8,9,16,17), indicating it's OK to notify during those hours.
- If the admin sets a `MSCAllowedNotificationWindowEnd` that is less than `MSCAllowedNotificationWindowStart`, the range displayed will cross midnight. For example, here `MSCAllowedNotificationWindowStart` is set to 22, and `MSCAllowedNotificationWindowEnd` is set to 6:
<img width="684" height="132" alt="image" src="https://github.com/user-attachments/assets/fc8d78a8-2352-496f-b5f9-8512ea16261e" />
<br/>This could be useful for organizations with different working hours.
- The preferences that control this feature must be defined either via configuration profile, or in `/Library/Preferences/ManagedInstalls.plist`. Since Managed Software Center runs as the unprivileged GUI user, it cannot read preferences stored in `/var/root/Library/Preferences`.


## Localization notes
- Locales (or date/time preferences) that use 24 hour time will display 24 hour time in the preferences window. For 12 hour time, "a" is always used to indicate AM and "p" is always used to indicate PM. That may not actually reflect local convention.
- There is one new text string ("Restrict update notifications to selected hours") that needs to be translated into the other 11 languages currently supported by Managed Software Center. 



