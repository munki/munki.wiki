Munki attempts to keep as much software as possible up-to-date in the background, without interrupting the user. But it will not update applications that are open and running (doing so risks crashing and data loss), and it cannot update macOS without user interaction.

For items Munki cannot update without user involvement, Munki notifies the user of pending updates. These notifications gradually become more intrusive the longer a piece of software's updates are deferred.

### Notification Center

The initial and least intrusive way Munki notifies users about pending updates is via the macOS Notification Center. Notifications appear in the upper-right corner of the main display:

![](https://github.com/munki/munki/wiki/images/nc_notification.png)

They do not steal focus, and the user can ignore or dismiss them. Further, users can use Notification Center's Do Not Disturb feature to temporarily suppress these notifications, perhaps while presenting or sharing their screen with others.

These notifications will appear approximately once each day. (The frequency is controllable by the `DaysBetweenNotifications` preference, which defaults to 1.) In other words, if such a notification appears, and the user dismisses it, in most cases (if the updates are still pending), another notification will appear the next day.

### Managed Software Center

If one or more updates have been pending for more than three days (by default, controllable via the `UseNotificationCenterDays` preference), Munki starts using a more aggressive notification strategy: instead of using Notification Center notifications, instead it launches the Managed Software Center application:

![](https://github.com/munki/munki/wiki/images/MSC_notification.png)

Since the Managed Software Center application is launched, it steals focus from whatever the user might have been doing, and is more disruptive. This notification mode does not (actually cannot) respect Notification Center's "Do Not Disturb", and so may appear during a presentation or screen sharing session.

Like the Notification Center notifications, these notifications will appear approximately once per day (again, controllable by the `DaysBetweenNotifications` preference).

### More aggressive notification

If one or more updates have been pending for more than 14 days (again, by default, controllable via the `AggressiveUpdateNotificationDays` preference), the notifications get more aggressive still. Managed Software Center is launched, and access to anything other than Managed Software Center is blocked:

![](https://github.com/munki/munki/wiki/images/aggressive_notification.png)

The menubar and other applications are not accessible. The user is highly encouraged to interact with Managed Software Center and install the updates. But they are not quite forced . A user can still type Command-Q to quit Managed Software Center. If they do, they'll see a dialog like this:

![](https://github.com/munki/munki/wiki/images/aggressive_notification_2.png)

The quit button is disabled for five seconds, again, to encourage installing the update(s) now. After five seconds have passed, the Quit button is enabled, and the user can quit.

![](https://github.com/munki/munki/wiki/images/aggressive_notification_3.png)

Munki will conținue to notify in this aggressive mode approximately once each day (again, controllable by the `DaysBetweenNotifications` preference) until the update(s) are installed.

### Preferences

Munki preferences that affect various aspects of update notifications:

| Key | Type | Default | Description |
| --- | -------- | ------- | ----------- |
| AggressiveUpdateNotificationDays | integer | 14 | Munki's more aggressive update behaviors begin when one or more updates have been pending for more than this number of days. Set it to 0 to never trigger the aggressive behavior.|
| AppleSoftwareUpdatesIncludeMajorOSUpdates | boolean | false | If true (and InstallAppleSoftwareUpdates is true), include Major OS updates when displaying/notifying about Apple updates. |
| DaysBetweenNotifications | integer | 1 | Number of days between user notifications from Managed Software Center. Set to 0 to have Managed Software Center notify every time a background check runs if there are available updates.|
| InstallAppleSoftwareUpdates | boolean | false | Prior to Munki 7, this would control whether or Munki would notify about and install Apple updates. With Munki 7, only notifications occur -- there is no attempt to install. |
| SuppressUserNotification | boolean | false | If true, Managed Software Center will never notify the user of available updates. Managed Software Center can still be manually invoked to discover and install updates.|
| UseNotificationCenterDays | integer | 3 | Number of days Notification Center notifications should be used before switching to launching Managed Software Center. See [[Notification Center Support]].|

#### Disabling notifications
Setting `SuppressUserNotification` to true will cause Munki to never notify users of pending updates.

#### Notifying less frequently
Increase the value for `DaysBetweenNotifications`. For example, setting `DaysBetweenNotifications` to 7 would cause Munki to notify approximately once a week.

#### Less-aggressive notifications
Increasing the value for `UseNotificationCenterDays` will cause Munki to use Notification Center notifications for a longer time before switching to launching Managed Software Center.  
Increasing the value for `AggressiveUpdateNotificationDays` will delay Munki's switch to the more aggressive notifications that take over the entire display. Set it to 0 to never notify aggressively.
