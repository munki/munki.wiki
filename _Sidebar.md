### [[macOS Golden Gate info]]
### [[macOS Tahoe info]]
### [[macOS Sequoia info]]

### Introduction
* [Getting Started](Home)
* [[Overview]]
* [[Discussion Groups]]
* [[Demonstration Setup]]
* [[Glossary]]
* [Frequently Asked Questions](FAQ)
* [[Contributing to Munki]]
* [[Release Notes]]

### Munki 7.5
  * [[Deployment]]

### Munki 7.4
  * [Introduction](Munki-7.4-Introduction)
    * [[Low Data Connection Support]]
    * [[Launch arguments for relaunched applications]]
    * [[Suggested Removals]]
    * [[Customizing Buttons for On Demand or Optional Installs]]
    * [[RestartActionForUninstall]]
  * [[Munki 7.4 localization needs]]

### Munki 7.2
  * [[Allowed notification windows]]

### Munki 7.1
* [Introduction](Munki-7.1-Introduction)
* New features
  * [[Assisted quit of blocking applications]]
  * [[Download retries]]
  * [LocalOnlyManifest changes](LocalOnlyManifest#munki-71-update)
* Changes
  * [managedsoftwareupate --installonly behavior](Munki-7.1-managedsoftwareupdate-changes)
  * [Display of Apple updates](Munki-7.1-display-of-Apple-updates)

### Munki 7
* [Introduction](Munki-7-Introduction)
* New features
  * [Customizing Managed Software Center's sidebar](Customizing-Managed-Software-Center-sidebar)
  * [version_script](version-script)
* [Removed features](munki-7-removed-features)
* [[Python removal]]
  * [[Installing Munki 6's Python]]
* [PPPC/TCC for Munki 7](PPPC-Privacy-permissions#munki-7)
* [Middleware for Munki 7](Middleware#munki-7-notes)
* [Logging](Munki-7-Logging)
* [Installation package changes](Munki-7-package-changes)
* [Launchd job changes](Munki-7-launchd-job-changes)

### Munki 6
* [Introduction](Munki-6-Information)
* [[Staging macOS Installers]]
* [Apple update changes](Munki-6-Apple-update-changes)
* [[Default Installs]] (Munki 6.1)
* [[Conditional Application Data]] (Munki 6.5)

### Managed Software Center
- [Introduction](Managed-Software-Center-Introduction)
- [[Munki Links]]
- [[Product Icons|Product icons]]
- [[Screenshots In Product Descriptions|Screenshots in Product Descriptions]]
- [[Client Customization|Client customization]]
- [Customizing the sidebar](Customizing-Managed-Software-Center-sidebar)
- [[Custom Help Content|Custom Help content]]
- [Featured Items](Featured-Items-in-Managed-Software-Center)
- Update Notifications:
  - [Overview](update-notifications-overview)
  - [[Notification Center Support]]
  - [Additional update encouragement](additional-update-encouragement)
  - [Aggressive update notifications](aggressive-update-notifications-in-munki)
  - [AggressiveUpdateNotificationDays preference](aggressiveupdatenotificationdays-preference)
- [[Managed Software Center Logging]]
- [Localization](Localization-Guide-For-Managed-Software-Center)
  - [[Munki 7.4 Localization needs]]

### Command-line Tools
- [[Introduction]]
- [[iconimporter]]
- [[makepkginfo]]
- [[munkiimport]]
- [[managedsoftwareupdate]]
- [[makecatalogs]]
- [[manifestutil]]
- [[repoclean]]

### Munki configuration
- [[Preferences]]
- [[Default Repo Detection]]
- [[Default Manifest Resolution]]
- [[Managed Preferences Support In Munki]]
- [[Apple Software Updates With Munki]]
- Additional macOS configuration for Munki:
  - [Login Items and Extensions](login-items)
  - [[PPPC Privacy permissions]]

### Manifests
- [[Manifests]]
  - [An Opinionated Guide](An-opinionated-guide-to-Munki-manifests)
- [[Conditional Items]]
  - [[Conditional Application Data]]
- [[LocalOnlyManifest]]

### Catalogs
- [[Using Munki Catalogs]]

### Pkginfo
- [Introduction to Pkginfo Files](Pkginfo-Files)
- [[Supported Pkginfo Keys]]
- [[Important Pkginfo Features]]
- Installer type details:
  - [[CopyFromDMG]]
  - [nopkg items](nopkgs)
- Pkginfo in Operation:
  - [[How Munki Finds an Item from Catalogs]]
  - [[How Munki Decides What Needs To Be Installed]]
- [[Version comparisons]]

### Common Munki operations
- [[Installing Software]]
- [[Uninstalling Software]]

### More Munki Features
- [[Default Installs]]
- [[Removal of Unused Software]]
- Upgrading macOS:
  - [[macOS Installer Application support]]
  - [[Staging macOS Installers]]
- Apple Updates:
  - [[Apple Software Updates With Munki]]
  - [Manual Apple Updates in Munki 5](manual-apple-updates-in-Munki-5)
  - [Apple update changes in Munki 6](Munki-6-Apple-update-changes)
  - [[Apple update changes in Munki 7]]

### Advanced Munki
- Securing the Munki repo
  - [Using SSL client certificates](Using-Munki-With-SSL-Client-Certificates)
  - [[Using Basic Authentication]]
- Preflight And Postflight Scripts
  - [Introduction](Preflight-And-Postflight-Scripts)
  - [[Dynamic Client Configurations Via Preflight Scripting]]
  - [[WPKG like Dynamic Manifests Without CGI]]
- [[Managed Software Center Logging]]
- [[Munki With Git]]
- [[Bootstrapping With Munki]]
- [[License Seat Tracking]]
- [[LaunchD Jobs and Changing When Munki Runs]]
- [Web Request Middleware](Middleware)
- [[Repo Plugins]]
- [[Downgrading Software]]
- [[Downgrading Munki tools]]
- [[Authorized Restarts]]
- [[Allowing Untrusted Packages]]
- [[On Demand Items]]

### Related tasks
- [AutoPkg](https://github.com/autopkg/autopkg#autopkg)
- [[Repackaging]]
- [[Creating Disk Images]]
- Stupid Munki Tricks
  - [Introduction](What-Are-Stupid-Munki-Tricks)
  - [[Managing Printers With Munki]]
  - [[Managing Admin Rights With Munki]]

### More
- [[Troubleshooting]]
- [[Professional Support]]
- [[Building Munki packages]]
- [[Signing Munki]]
- [[Removing Munki]]
- [[Who's Using Munki]]
- [[More Links And Tools]]

### Product-specific notes
- [[App Store Apps]]
- [Adobe Creative Cloud](Munki-And-Adobe-Creative-Cloud)
- [Cortex XDR](Cortex-XDR)
- [[GarageBand]]
- [[Rosetta2]]
- [[Xcode]]
- [[Updating Munki Tools]]

### Legacy Documentation
- [[Munki 3 Information]]
- [[Munki 4 Information]]
- [[macOS Sonoma info]]
- [[macOS Monterey Info]]
- [[macOS Ventura info]]
- [make_munki_mpkg.sh](Compiling-from-source-with-make_munki_mpkg.sh)
- [make_munki_mpkg_from_git.sh](Compiling-from-source-with-make_munki_mpkg_from_git.sh)
- [[Munki packages and restarts]]
- [[Pkginfo For Apple Software Updates]]
- [[Managing Configuration Profiles]]
- [[Configuration Profile Emulation]]
- [softwareupdate and Configuration profile notes](softwareupdate-and-configuration-profile-notes)
- [[About Munki's Embedded Python]]
- [[Customizing Python for Munki]]
- [[Modular Imaging with Munki]]
- [[Report Broken Client]]
- [[Munki Configuration Script]]
- Microsoft Office
  - [Office 2008](Munki-And-Office-2008)
  - [Office 2011 updates](Munki-And-Office-2011-Updates)
  - [Office 2016](Munki-And-Office-2016)
- Adobe Products
  - [[Adobe Flash Player]]
  - [Acrobat 9 Pro](Munki-And-Acrobat-9-Pro)
  - [CS3](Munki-And-Adobe-CS3)
  - [CS4](Munki-And-Adobe-CS4)
  - [CS5](Munki-And-Adobe-CS5)
  - [CS5 updates](Munki-And-Adobe-CS5-Updates)
  - [CS5 update dependencies](Adobe-CS5-Update-Dependencies)
  - [CS6](Munki-And-Adobe-CS6)
- Upgrading macOS:
  - [Installing macOS (legacy)](Installing-macOS)
  - [Major macOS upgrade notes](major-macos-upgrade-notes)

