By using additional keys in the pkginfo file, admins can designate installs/updates or uninstalls that Munki should attempt to install silently in the background before the user is notified of any remaining installs/updates/removals.

This feature should be used with care. Installs may occur while the user is running the application being updated or removed. (Use [blocking_applications](Blocking-Applications) to make this less likely.) Unattended installs/uninstalls are attempted in the background during automatic background runs. If Munki cannot install/remove an item in an unattended manner (because a blocking_application is running), it will try during future runs, and will also display the update in Managed Software Center if the update is still available at the time Managed Software Center is invoked.

This is not a way to hide software that will be installed or removed from users; it's merely a hint to Munki that it should attempt install or removal without first prompting the user.

`unattended_install` applies to [`managed_installs`](Manifests#managed_installs) and [`managed_updates`](Manifests#managed_uninstalls), and `unattended_uninstall` applies to [`managed_uninstalls`](Manifests#managed_uninstalls).

Below is an example of the unattended pkginfo keys, where the install would not be unattended (the user will be notified as normal), and the uninstall is unattended (package will be uninstalled in the background).

```xml
    <key>unattended_install</key>
    <false/>
    <key>unattended_uninstall</key>
    <true/>
```

**Note**: these are optional keys: setting them to false is the same as omitting the keys altogether.

You cannot use `unattended_install` or `unattended_uninstall` with items that require a logout or restart for what I hope are obvious reasons.
