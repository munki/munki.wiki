### Munki tools version
If you are testing Munki with a beta of macOS Big Sur, you'll want to be using code from the Munki5dev branch. This code will eventually be the Munki 5.1 release.

Munki 5.0.1 and earlier are not compatible with macOS Big Sur.

Until there is a Munki 5.1 release (or release candidate), you'll need to build your own.

https://github.com/munki/munki/wiki/Building-Munki-packages

```
./code/tools/make_munki_mpkg_from_git -b Munki5dev
```

### What works

- Most Munki functionality seems to work as expected.
- I've successfully upgraded a VM and a real M from 10.15.6 to Big Sur Beta 3 and Beta 4, respectively, using Munki's support for OS upgrades, but this issue -- https://github.com/munki/munki/issues/1009 -- causes Munki to attempt to reinstall Big Sur if you give your "InstallBigSur" item version 11.0. As a workaround, give it a version of 10.16.

### What doesn't

- Configuration profile installation no longer works, and this is expected under Big Sur, since Apple has removed the install functionality from the `profiles` command-line tool. There is an experimental branch -- [bigsur-profiles](https://github.com/munki/munki/tree/bigsur-profiles) -- that does provide some managed preferences support using existing configuration profiles. Of course, Apple's party line is you should move all profile installation to MDM.

### Other known issues
#### Big Sur-related
https://github.com/munki/munki/labels/BigSur-Issue
#### Other Munki 5.1 issues
https://github.com/munki/munki/labels/Munki5.1-issue