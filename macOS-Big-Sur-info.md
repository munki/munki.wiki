### Munki tools version
If you are testing Munki with a beta of macOS Big Sur, you'll want to be using a beta of Munki 5.1, or code from the Munki5dev branch.

Munki 5.0.1 and earlier are not compatible with macOS Big Sur.

Beta/Preview Releases of Munki 5.1 are available here: https://github.com/munki/munki/releases

You can build your own package in the case you'd like to test changes that have not yet been published in a packaged release:

https://github.com/munki/munki/wiki/Building-Munki-packages

```
./code/tools/make_munki_mpkg_from_git -b Munki5dev
```

### What works

- Most Munki functionality seems to work as expected.
- I've successfully upgraded a VM and a real M from 10.15.6 to Big Sur Beta 3 and Beta 4, respectively, using Munki's support for OS upgrades.

### What doesn't

- Configuration profile installation no longer works, and this is expected under Big Sur, since Apple has removed the install functionality from the `profiles` command-line tool. There is an experimental branch – [bigsur-profiles](https://github.com/munki/munki/tree/bigsur-profiles) – that does provide some managed preferences support using existing configuration profiles. Of course, Apple's recommendation/expectation is you should move all profile installation to MDM, but that makes it difficult to tie the install/removal of a management profile with the install/removal of the software it manages.

### Other known issues
#### Big Sur-related
https://github.com/munki/munki/labels/BigSur-Issue
#### Other Munki 5.1 issues
https://github.com/munki/munki/labels/Munki5.1-issue