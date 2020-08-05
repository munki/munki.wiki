### Munki tools version
If you are testing Munki with a macOS Big Sur Beta, you'll want to be using code from the Munki5dev branch. This code will eventually be the Munki 5.1 release.

Munki 5.0.1 and earlier are not compatible with macOS Big Sur.

Until there is a Munki 5.1 release (or release candidate), you'll need to build your own.

https://github.com/munki/munki/wiki/Building-Munki-packages

```
./code/tools/make_munki_mpkg_from_git -b Munki5dev
```

### Known issues
#### Big Sur-related
https://github.com/munki/munki/labels/BigSur-Issue
#### Other Munki 5.1 issues
https://github.com/munki/munki/labels/Munki5.1-issue