## A collection of known issues and workarounds

### Munki fails to complete installations or modify certain files

Starting with macOS Ventura, Munki may need PPPC/TCC privacy permissions to modify some files and update some applications.

To grant Munki the needed permissions deploy a [PPPC configuration profile](https://github.com/munki/munki/wiki/PPPC-Privacy-permissions) via MDM.