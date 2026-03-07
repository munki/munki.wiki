### Introduction

Managed Software Center can now assist the user with quitting (and relaunching) running applications that block the install of pending updates.

This new feature is not enabled by default. Admins must set one or more preferences to enable (and configure) this new feature.

#### New ManagedInstalls preferences:

These preferences allow the admin to "opt-in" to the new assisted quit feature in Managed Software Center.

| Key | Type | Default | Description |
| --- | -------- | ------- | ----------- |
| MSCOfferToQuitBlockingApps | Boolean | false | If true, if there are any running blocking_applications for pending updates, a sheet will be displayed allowing the user to direct Managed Software Center to attempt to quit the blocking applications.|
| MSCOfferToForceQuitBlockingApps | Boolean | false | If this (and MSCOfferToQuitBlockingApps) is true, if a "polite" attempt to quit an application fails, a button to force quit the application will be displayed. |
| MSCOfferToUpdateOthers | Boolean | false | If there is a mix of pending updates, some of which are blocked by open applications, and some that are not, and this preference is true (and so is MSCOfferToQuitBlockingApps), a button will be shown to allow users to proceed with updating the non-blocked updates. |

#### New pkginfo keys:

These keys affect the behavior of the new assisted quit feature in Managed Software Center. They are ignored/have no effect unless `MSCOfferToQuitBlockingApps` is true.

| Key | Type | Default | Description |
| --- | -------- | ------- | ----------- |
| blocking_applications_quit_script | String | <empty> | A optional script to quit open blocking applications for this item. <br>**Important**: this script runs as the current GUI user, not as root. |
| blocking_applications_manual_quit_only | Boolean | false | If true, Managed Software Center will not attempt to quit the blocking_applications for this item; instead they must be manually quit by the user. |
