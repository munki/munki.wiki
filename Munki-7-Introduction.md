### Introduction

Munki 7 is a major new release of the Munki tools. All of the command-line tools that were previously Python scripts have been rewritten in Swift. Additionally, Munki 7 no longer includes a Python interpreter. There are a few new features, but the transition to Swift was also an opportunity to remove some older features that are no longer useful or functional. See [Removed features](munki-7-removed-features) for details.

### Compatibility

Munki 7 is compatible with Intel and Apple silicon. Initial development and testing was done on Sonoma; more recent development and testing was done on Sequoia and the Tahoe betas. Some very basic testing was done on macOS 10.15.7. Munki 7 should be compatible with macOS 10.15 through macOS 26.

### More information
* [Customizing Managed Software Center's sidebar](Customizing-Managed-Software-Center-sidebar)
* [version_script](version-script)
* [[Python removal]]
* [Removed features](munki-7-removed-features)
* [PPPC/TCC for Munki 7](PPPC-Privacy-permissions#munki-7)
* [Middleware for Munki 7](Middleware#munki-7-notes)
* [Logging changes](Munki-7-logging)
* [Installation package changes](Munki-7-package-changes)
* [Launchd job changes](Munki-7-launchd-job-changes)

### Upgrading to Munki 7
* [MacSysAdmin 2025: Introducing Munki 7](https://www.youtube.com/watch?v=cNFnIPLltlg)
* [Alan Siu: Upgrading from Munki 6 to Munki 7 - Don't be Scared!](https://www.alansiu.net/2025/12/15/upgrading-from-munki-6-to-munki-7-dont-be-scared/)