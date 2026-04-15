### Introduction

In Munki 7.1, the display of available Apple softwareupdates on Managed Software Center's Updates "page" has changed.

### Updates view

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/2cdf11c6-bc4d-4925-a069-be41271d1cad" />

When displaying available Apple updates, these updates now appear in a new section at the top of the Updates view, with the message "1 available Apple update" (or "N available Apple updates" if there are more than one). The "action" button the right side, instead of saying "Update" or "Update all", is labeled "Show". Clicking the button opens System Preferences/System Settings to the Software Update pane.

### macOS out-of-date message

For Apple updates, Munki 7.1 now tracks how long macOS has been out-of-date. Previously, it would tell you how long the the current macOS update had been available, which for users who've avoided multiple macOS updates, might make them think they are less behind on updates than they actually are. In Munki 7.1, instead of a message telling you how long the current macOS update has been available, instead the message tells you how long macOS has been out-of-date. In the example below, the Mac is running macOS 26.3, and macOS 26.4.1 was released a few days ago.

<img width="1000" alt="macOS out-of-date image" src="https://github.com/user-attachments/assets/3a726beb-0d7d-43c7-8782-40dfa6b36d37" />

### Option to skip updates that require a logout or restart

If the admin sets the ManagedInstalls preference `MSCOfferToUpdateOthers` to true, they can elect to skip updates that have running blocking applications and install the other updates. They can also choose to skip updates that require a logout or restart and install the remaining updates. There's a change in the logout and restart warnings to support this.

<img width="300" height="206" alt="Screenshot 2026-03-10 at 9 35 55 PM" src="https://github.com/user-attachments/assets/b79b265e-c043-4304-b550-90b5d4f414a9" />
