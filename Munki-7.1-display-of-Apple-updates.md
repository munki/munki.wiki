### Introduction

Starting with Beta 4 of Munki 7.1, the display of available Apple softwareupdates on Managed Software Center's Updates "page" has changed.

This page exists primarily to assist those working on localization of the new button titles and status messages.

### Updates view

<img width="1009" height="574" alt="Screenshot 2026-03-08 at 5 30 08 PM" src="https://github.com/user-attachments/assets/09881998-ba92-43f3-b7f0-3ffc8e42d2e7" />

When displaying available Apple updates, these updates now appear in a new section at the top of the Updates view, with the message "1 available Apple update" (or "N available Apple updates" if there are more than one). The "action" button the right side, instead of saying "Update" or "Update all", is labeled "Show". Clicking the button opens System Preferences/System Settings to the Software Update pane.

When Apple updates are available and displayed, the status message for other managed updates changes slightly from previous. It will be one of the following: "No additional pending updates", "1 additional pending update", or "N additional pending updates" where N is the number 2 or more.

All of these new phrases need to be localized.

### Apple update "encouragement"

When there are available Apple updates _and_ pending managed updates and a user first clicks the Update/Update All button next to the managed updates, the user is reminded that there are Apple updates to be installed:

<img width="262" height="251" alt="Screenshot 2026-03-10 at 9 30 40 PM" src="https://github.com/user-attachments/assets/6ad2e78d-17f3-46b7-b095-24880577cdae" />

The message displayed has been shortened compared to earlier releases of Munki, and the wording is dynamic, referring to "System Preferences" on older versions of macOS that feature that app, and to "System Settings" on newer versions of macOS with the updated naming. Additionally, the icon of the System Preferences or System Settings app is displayed.

Again, this new text needs to be localized.

### Not a volume owner on Apple silicon

When a user clicks "Show" next to available Apple updates and the user is not a volume owner on the current startup disk, the warning below is presented:

<img width="263" height="336" alt="Screenshot 2026-03-10 at 9 56 37 PM" src="https://github.com/user-attachments/assets/756cb3b2-88e7-40ed-b7bf-06181f11c9e0" />

The warning text needs to be localized.

### Option to skip updates that require a logout or restart

If the admin sets the ManagedInstalls preference `MSCOfferToUpdateOthers` to true, they can elect to skip updates that have running blocking applications and install the other updates. With the release of 7.1b4, they can also choose to skip updates that require a logout or restart and install the remaining updates. There's a change in the logout and restart warnings to support this.

<img width="300" height="206" alt="Screenshot 2026-03-10 at 9 35 55 PM" src="https://github.com/user-attachments/assets/b79b265e-c043-4304-b550-90b5d4f414a9" />

The title of the new "Skip updates requiring logout or restart" button needs to be localized.
