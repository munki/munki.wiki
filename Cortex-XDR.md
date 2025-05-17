### Introduction

Cortex XDR is bundled as a .zip file which includes three items:
1. `Cortex XDR.pkg`, the installer package itself
1. `Cortex XDR Uninstaller.app`, an uninstaller app. Please note, the the uninstaller must match the exact version installed on the client.
1. `Config.xml`, the required configuration settings. **This file must be in the same directory as the .pkg file when it is run.**

_Because the `Config.xml` file is required to be located in the same directory as the `Cortex XDR.pkg` installer, XDR must be packaged as a DMG file for Munki to properly handle the installation._

### Downloading the .zip file

1. In your organization's XDR dashboard, navigate to `Endpoints` -> `Agent Installations`
1. Click on the `Create` button
1. Set `Platform` to `macOS`
1. Choose the appropriate version
1. Name the package
1. At this point, XDR will generate the .zip file and once it's done, right-click on the latest installer, and choose `Download macOS Installer`

### Create a DMG

1. Unzip the downloaded file
1. Open Disk Utility and choose `File` -> `New Image` -> `New Image From Folder` (⌘⇧N)
1. Choose the folder of the extracted archive
1. Leave Encryption set to `None` and set Image Format to `read-only`
1. Click Save

![Screen Recording 2025-04-15 at 12 53 35 PM](https://github.com/user-attachments/assets/63833b37-1b2a-40ca-80d6-bb05cb06a496)

### Add to Munki Repo

1. Use [[munkiimport]] or your preferred method to add the package to your repo