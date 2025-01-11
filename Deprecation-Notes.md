As of September 2024, the following Munki features are considered deprecated and will be removed in a future Munki release:

- Bundled Python: a future release of Munki will remove all dependency on Python and will no longer include a bundled version of Python.
- Installation of Apple software updates. Munki currently does not install Apple updates on Apple silicon,  but instead prompts the user to use Apple tools (System Settings app; `softwareupdate`) to do so. A future release will extend this behavior to Intel Macs as well.
- Special support/treatment of Adobe Creative Cloud packages (and other special Adobe installer types). The following installer_types will no longer be supported:  `AdobeSetup, AdobeUberInstaller, AdobeAcrobatUpdater, AdobeCS5AAMEEPackage, AdobeCS5PatchInstaller, AdobeCCPInstaller`  Additionally, the following uninstall_methods will no longer be supported: `AdobeSetup, AdobeUberUninstaller, AdobeCS5AAMEEPackage, AdobeCCPUninstaller`
- Support for configuration profile install and removal (https://github.com/munki/munki/wiki/Managing-Configuration-Profiles). Installer_type `profile` will no longer be supported.
- Apple update metadata (https://github.com/munki/munki/wiki/Pkginfo-For-Apple-Software-Updates) Installer_type `apple_update_metadata` will no longer be supported.
- `appdmg` installer_type (this has been deprecated for years, but support will be removed in the near future): https://github.com/munki/munki/wiki/App-Dmg-Package-Notes
- `suppress_bundle_relocation` pkginfo key. This only ever worked for bundle-style packages.
