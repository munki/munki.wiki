The following features, supported in earlier versions of Munki, are no longer supported in Munki 7:

  - The `startosinstall` installer_type, used to install macOS major upgrades on Intel Macs is no longer supported. The `stage_os_installer` installer_type works on both Intel and Apple silicon, and is supported in Munki 7.

  - Installation of Apple software updates. Munki 6 does not install Apple updates on Apple silicon, but instead prompts the user to use Apple tools (System Settings app; softwareupdate) to do so. Munki 7 extends this behavior to Intel Macs as well.

  - Apple update metadata (https://github.com/munki/munki/wiki/Pkginfo-For-Apple-Software-Updates) The installer_type `apple_update_metadata` is no longer supported.

  - The following Adobe installer_types are no longer supported:
    - AdobeSetup
    - AdobeUberInstaller
    - AdobeAcrobatUpdater
    - AdobeCS5AAMEEPackage
    - AdobeCS5PatchInstaller
    - AdobeCCPInstaller
  - Additionally, the following uninstall_methods are no longer supported:
    - AdobeSetup
    - AdobeUberUninstaller
    - AdobeCS5AAMEEPackage
    - AdobeCCPUninstaller
  - To use Munki 7 to install Adobe software, use the Adobe admin console to create Apple installer packages (that Munki can install via its support for Apple installer packages).

  - The installer_type `profile` is no longer supported. Munki 7 has no support for the installation or removal of configuration profiles, and additionally, support for configuration profile "emulation" has been removed as well. Admins should be using an MDM solution to manage configuration profiles on macOS.

  - The `appdmg` installer_type is no longer supported (this has been deprecated for well over a decade): https://github.com/munki/munki/wiki/App-Dmg-Package-Notes

  - The `suppress_bundle_relocation` pkginfo key is no longer supported. This only ever worked for bundle-style packages.

  - The `report_broken_client` script is no longer supported by `managedsoftwareupdate`. This script was used to report certain issues with the Python interpreter, and so is no longer relevant. (See [[Report Broken Client]])