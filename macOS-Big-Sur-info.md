### Munki tools version
macOS Big Sur requires Munki 5.1 or later.

Munki 5.0.1 and earlier are not compatible with macOS Big Sur.

Releases of Munki 5.1 and later are available here: https://github.com/munki/munki/releases

#### Limitations
Due to changes in the `profiles` command, Munki cannot install configuration profiles on macOS Big Sur. Apple's recommendation is to use MDM to install all configuration profiles.

Munki 5.2 (in development) will have a partial substitute for configuration profile installation on Big Sur that might help during your transition: [[Configuration Profile Emulation]]

