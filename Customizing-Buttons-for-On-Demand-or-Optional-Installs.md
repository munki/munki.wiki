> [!NOTE]
>
> This page describes a Munki 7.4 feature. Munki 7.4 is currently in development. Test this configuration with a Munki 7.4 development or beta client before deploying it broadly.

**This new feature requires a build of Munki 7.4.0.5861 or later.**

### Introduction
[OnDemand Items](On-Demand-Items) are sometimes used to trigger something that is not strictly a software install. Some admins use OnDemand items to allow users to run scripts or do other actions. Until Munki 7.4, all items in Managed Software Update would have buttons with action labels like "Install", "Update", or "Remove", which might not be the best fit for, say, running a script.

Munki 7.4 introduces support for customizing the "action" labels for specific items in Managed Software Center. There are six action labels that can be customized:

- "Install" - this is the default button label to trigger an install of an item
- "Installing" - this is the default text displayed while the item is being downloaded and installed
- "Installed" - this is the default text displayed for an item that is currently installed and that cannot be removed.
- "Remove" - this is the default button label to trigger a removal (uninstall) of an item
- "Removing" - this is the default text displayed while the item is being removed
- "Update" - this is the default button label for an item that is present, but out-of-date, and for which Munki has an update.

<img width="777" height="254" alt="image" src="https://github.com/user-attachments/assets/f12d577e-7c7b-4737-82f4-90833e527775" /><br/>
&nbsp;&nbsp;&nbsp;<img width="311" height="119" alt="image" src="https://github.com/user-attachments/assets/02c831e9-da3e-411d-b2b4-b6bdedadb0d5" />

For OnDemand items, only "Install" and "Installing" make sense to customize, since Munki never treats an OnDemand item as currently installed (and therefore the other action "states" don't apply).

For other optional items that are not OnDemand, you can customize all six action labels if you'd like.

Action labels are customized on a per-item basis by adding a `custom_action_labels` dictionary to the item's pkginfo.

### `custom_action_labels` dictionary
`custom_action_labels` is a dictionary. Supported keys are the six listed above in lowercase. All are optional; any key not provided will use Managed Software Center's default action label.

The value for each key is a string. These are button labels, and should be brief, simple text. Avoid characters that can be interpreted as HTML tags -- they will almost certainly not work correctly, and may cause parts of the text to be omitted entirely.

Generic example:
```xml
      <key>custom_action_labels</key>
      <dict>
          <key>install</key>
          <string>Request</string>
          <key>installing</key>
          <string>Requesting</string>
          <key>installed</key>
          <string>Requested</string>
          <key>remove</key>
          <string>Cancel</string>
          <key>removing</key>
          <string>Cancelling</string>
          <key>update</key>
          <string>Confirm</string>
      </dict>
```

OnDemand example:
```xml
      <key>custom_action_labels</key>
      <dict>
          <key>install</key>
          <string>Reconfigure</string>
          <key>installing</key>
          <string>Reconfiguring</string>
      </dict>
```

Note that the label strings use normal capitalization even though the button labels become upper-cased. Status messages in the Updates window may use the same text while an action is in progress, so capitalizing the text is recommended.

### Localization
You may provide customizations in multiple languages via the same mechanism used for localizing `display_name`, `description`, and other user-visible pkginfo keys. See [Pkginfo Localized Strings](Pkginfo-Localized-Strings).