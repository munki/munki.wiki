> [!NOTE]
> Currently there are no strings needing new translation for Munki 7.1. Translation improvements are always possible, though.

### Introduction

Munki 7.1 includes a new feature in Managed Software Center: users can now ask Managed Software Center to attempt to quit (and optionally relaunch) applications that are blocking updates from being completed.

The new UI needs to be translated into the various languages supported by Managed Software Center.

(As of this writing, the code for Munki 7.1 is in the `Munki7_1dev` branch.)

### New UI Elements

#### Sheet to quit blocking applications

<img width="470" height="414" alt="Screenshot 2026-02-25 at 3 51 08 PM" src="https://github.com/user-attachments/assets/427c44f0-4bf6-4a02-881b-868ea066dd5a" />

In a new sheet that offers to quit blocking applications, there are three new buttons with titles that need to be translated. All three of these buttons should be translated:
- A checkbox with the title "Reopen applications after update". When checked, this causes Managed Software Center to attempt to relaunch the blocking applications after the updates are completed.
```
/* Reopen apps after update checkbox */
"Reopen applications after update" = "Reopen applications after update";
```
- The primary action button with the title "Quit Apps and Update". This causes Managed Software Center to attempt to quit the blocking applications.
```
/* Quit Apps and Update button title */
"Quit Apps and Update" = "Quit Apps and Update";
```
- A secondary action button with the title "Skip and Update Others". This causes the items with the blocking applications to be skipped, and for `managedsoftwareupdate` to install or remove other pending items not affected by the blocking applications.
```
/* Skip and Update Others button title */
"Skip and Update Others" = "Skip and Update Others";
```

<img width="474" height="420" alt="Screenshot 2026-02-25 at 3 53 01 PM" src="https://github.com/user-attachments/assets/0c336999-31ba-4ef9-bab2-d679fa3efcee" />

- If the admin has specified a specific item requires a manual quit, or Managed Software Center cannot "politely" quit an application and the admin has not set the preference `OfferToForceQuitBlockingApps` to true, a "Manual quit required" label may be shown next to the item. This label should be translated.

```
/* Manual quit required label */
"Manual quit required" = "Manual quit required";
```

<img width="484" height="433" alt="Screenshot 2026-02-25 at 3 51 31 PM" src="https://github.com/user-attachments/assets/90d132ea-d7d7-4091-a4f8-d7814ea16662" />

- If the admin has set the preference `OfferToForceQuitBlockingApps` to true and Managed Software Center cannot "politely" quit an application, a small "Force Quit" button may be displayed next to the item. Clicking this button will cause Managed Software Center to attempt to force quit the application. The title of this button should be translated.
```
/* Force Quit button title */
"Force Quit" = "Force Quit";
```

<img width="458" height="404" alt="Screenshot 2026-02-26 at 1 33 41 PM" src="https://github.com/user-attachments/assets/0f6189c5-f932-4aeb-b184-511772b156b2" />

- If the user clicks a "Force Quit" button, a confirmation dialog is shown. Both the title and detail text should be translated.
```
/* Force Quit confirmation title */
"Force Quit Application?" = "Force Quit Application?";

/* Force Quit confirmation message */
"Are you sure you want to force quit \"%@\"? Any unsaved changes may be lost." = "Are you sure you want to force quit \"%@\"? Any unsaved changes may be lost.";
```

### Additional tasks
The intention is that the new sheet for quitting blocking applications will size appropriately for the content, so that languages that take up more horizontal space than English should still result in a legible and reasonably attractive layout of the sheet. But please verify this is the case for each language you work on.


### Munki 7.1b4 changes

There are additional changes in Munki 7.1b4 that require localization. See [here](Munki-7.1-display-of-Apple-updates) for screenshots and context. The actual strings are:

```
/* Multiple managed updates message */
"%@ additional pending updates" = "%@ additional pending updates";

/* Multiple Apple updates message */
"%@ available Apple updates" = "%@ available Apple updates";

/* One managed update message */
"1 additional pending update" = "1 additional pending update";

/* One Apple update message */
"1 available Apple update" = "1 available Apple update";

/* No Apple updates message */
"Apple software is up to date" = "Apple software is up to date";

/* No managed updates message */
"No additional pending updates" = "No additional pending updates";

/* Show Apple updates button title */
"Show" = "Show";

/* Skip Apple updates button title */
"Skip Apple updates" = "Skip Apple updates";

/* Skip updates requiring logout or restart button text */
"Skip updates requiring logout or restart" = "Skip updates requiring logout or restart";

/* Apple Software Updates Pending detail */
"You must install these updates using %@." = "You must install these updates using %@.";
/* Note: in the above string, %@ is replaced with the localized display name of System Preferences.app or System Settings.app */

/* Apple Updates Not volume owner detail */
"Your user account is not an owner of the current startup volume.\nYou cannot install Apple Software Updates at this time.\n\nContact your systems administrator." = "Your user account is not an owner of the current startup volume.\nYou cannot install Apple Software Updates at this time.\n\nContact your systems administrator.";
```

### macOS out-of-date message

When there is an available macOS update, but the machine is actually multiple updates behind, Managed Software Center will display "macOS has been out-of-date for X days."

```
/* macOS out-of-date days message */
"macOS has been out-of-date for %@ days." = "macOS has been out-of-date for %@ days.";
```
In the example below, the Mac is running macOS 26.3. macOS 26.4 was released three days ago, but macOS 26.3.1 was released 22 days ago and so macOS has been out-of-date for 22 days.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/d12a98e6-734e-463a-a217-548050895f45" />

