### preinstall_alert | preuninstall_alert | preupgrade_alert

pkginfo files can optionally contain `preinstall_alert`, `preupgrade_alert` and `preuninstall_alert` keys. This allows an admin to prompt the user with a message from which the user can confirm or cancel after they click **Install** or **Remove** on an optional install. Confirming will continue the install/uninstall action, cancelling will cancel the install/uninstall action. The default action on the alert is **Cancel**

These are intended for use with only Optional Installs -- if a user clicks Install on an optional item, if a preinstall_alert is present it will be displayed. If an older version is already installed, and there is a preupgrade_alert present, it will be displayed. If they attempt to remove the optional item and a preuninstall_alert is present, it will be displayed. (A preinstall_alert or preupgrade_alert will not work for a managed install.)

Uses for this would be where a software package has extra detail a user needs to be aware of before installing, updating, or removing, e.g.
* performing an OS upgrade or package install that may take some time
* software that has a brief condition of use (provided, but unsupported).
* install or uninstall of software that may have repercussions (uninstalling this package means you will no longer be able to access foo)

The format for the keys is the same for all three and contains a dictionary of items, all of which are optional

```xml
    <key>preinstall_alert</key> 
    <dict>
        <key>alert_title</key>
        <string></string>
        <key>alert_detail</key>
        <string></string>
        <key>ok_label</key>
        <string></string>
        <key>cancel_label</key>
        <string></string>
    </dict>
```
```xml
    <key>preupgrade_alert</key> 
    <dict>
        <key>alert_title</key>
        <string></string>
        <key>alert_detail</key>
        <string></string>
        <key>ok_label</key>
        <string></string>
        <key>cancel_label</key>
        <string></string>
    </dict>
```
```xml
<key>preuninstall_alert</key> 
    <dict>
        <key>alert_title</key>
        <string></string>
        <key>alert_detail</key>
        <string></string>
        <key>ok_label</key>
        <string></string>
        <key>cancel_label</key>
        <string></string>
    </dict>
```
| Key          | Type   | Notes                                 | Default Value |
|--------------|--------|---------------------------------------|---------------|
| alert_title  | string | the main alert message text           | Attention     |
| alert_detail | string | informative text to explain the alert further     | Some conditions apply to this software.  Please contact your administrator for more details |
| ok_label     | string | label text of the confirmation button | OK            |
| cancel_label | string | label text of the cancel button       | Cancel        |

All keys are optional and will use the default text if not specified. **This is explicit** so if you include a key but leave it blank, it will replace the default value with blank text. For example, if you only wanted to specify alert_detail you would only specify the alert_detail key and string pair in the dictionary item like so:

```xml
    <key>preinstall_alert</key> 
    <dict>
        <key>alert_detail</key>
        <string>Some important information regarding this package</string>
    </dict>
```