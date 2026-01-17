`force_install_after_date` is an optional pkginfo key.

Using this key, admins can designate installs/updates to forcefully logout and/or restart a machine in order to install a package.  Given that this feature has the potential to forcefully restart a machine while a user is performing work or has unsaved work open, it should be used wisely and and admins should provide sufficient notice to their users. We recommend setting force datetimes at least 2 weeks in the future.

#### Package Info Key

The pkginfo key, **force_install_after_date**, is a date value expressed in the following format: `yyyy-mm-ddThh:mm:ssZ`. For example, March 3rd 2026 at 1PM would be set like this:

```xml
<key>force_install_after_date</key>
<date>2026-03-03T13:00:00Z</date>
```

The date specified here is evaluated in local time, so all timezone specific information is stripped and ignored.  In the example above, clients will forcefully logout and perform the install at 1PM based on whatever the local time of the client machine is.

If you need an install/update requiring a logout/reboot to be forced as soon as possible, specify a date in the past. Do note that this may be highly disruptive to your users, though.

#### Notifications

When there are one or more items with force_install_after_date set in the list of pending updates, Managed Software Center will display additional informational text and alerts.

If the "deadline" for a forced install is more than a day away, Managed Software Center update notifications still only display based on the ManagedInstalls `DaysBetweenNotifications` setting, which defaults to once per day.

Starting at 240 minutes (4 hours) before the force datetime, Managed Software Center will be launched and brought to the front with a more intrusive warning notification.  This notification will be displayed at 240, 180, 120, 90, 60, 45, 30, 15, 10, and 5 minutes.  A final notification will also be displayed roughly 1 minute before force logout/restart.

#### Minimum Notification

If a machine is powered off or asleep while a force install is due to take place, it will start at 60 minutes worth of notifications. If the machine then is put asleep until that new 60-minute counter has been started, the machine will perform the force install within minutes of waking up.

For machines that do not have enough disk space to download the item which has a force install date attached to it, Munki will treat those the same way it treats powered off or asleep machines. Once enough disk space has been freed up for Munki to download the force-install item, Munki will set the new 60-minute counter.

#### Behavior with unattended installs
There may be cases in which you want to force-install an item that is ordinarily an unattended install but has blocking applications (so as not to update an application if it is running, for example). Even though the item may be marked as an unattended install, because it is a forced install, after the deadline, Munki will forcibly log the user out in order to ensure none of the blocking applications are running when Munki installs the item.

Users who do not want to be forcibly logged out for an otherwise unattended install can use Managed Software Center to install the pending item, and after that installation, Managed Software Center will cancel the forced logout. If the user updates or installs the pending item outside of Managed Software Center, there is no guarantee that the scheduled forced logout will get canceled.

#### Interaction with "SuppressUserNotification"
The Munki preference `SuppressUserNotification` has no effect on notifications for forced installs.
