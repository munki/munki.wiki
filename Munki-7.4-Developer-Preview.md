14 Sep 2026 -- Munki 7.4 "developer preview” (7.4.0.5861)

Changes from Munki 7.3:
- Support for building makecatalogs for Linux
- MSC.app assisted quit: Better handling of blocking processes that aren't application bundles
- managedsoftwareupdate/MSC.app: support for "optional_uninstalls". See [[Suggested Removals]].
- Support for deferring large downloads on low data connections. Thanks to Graham Gilbert. [#1371](https://github.com/munki/munki/pull/1371) [#1385](https://github.com/munki/munki/pull/1385) [#1387](https://github.com/munki/munki/pull/1387) [#1389](https://github.com/munki/munki/pull/1389). See [[Low Data Connection Support]].
- Support for additional launch arguments MSC re-launches blocking applications. Thanks to Nathaniel Strauss. [#1379](https://github.com/munki/munki/pull/1379) and [#1381](https://github.com/munki/munki/pull/1381). See [[Launch arguments for relaunched applications]].
- A fix for issues with caching manifests locally when the server-side organization changes, causing what was once a directory to be a file or vice-versa. Thanks to Nathaniel Strauss. [#1384](https://github.com/munki/munki/pull/1384)
- makecatalogs can optionally verify installer item hashes using a new `--check-hashes` option. Thanks to Alan Siu. [#1386](https://github.com/munki/munki/pull/1386)
- An improvement for error messages/error reporting when a download fails. Thanks to Rod Christiansen. [#1388](https://github.com/munki/munki/pull/1388)
- A fix for spurious error messages when using `unused_software_removal_info`. Thanks to Rod Christiansen. [#1390](https://github.com/munki/munki/pull/1390)
- Support for custom button/action labels for items in Managed Software Center. Thanks to Allister Banks. [#1383](https://github.com/munki/munki/pull/1383). See [[Customizing Buttons for On Demand or Optional Installs]]

Installer package:
https://github.com/macadmins/munki-builds/releases/download/v7.4.0.5861/munkitools-7.4.0.5861.pkg
Linux build of makecatalogs:
https://github.com/munki/munki/actions/runs/34861881405/artifacts/10355470816