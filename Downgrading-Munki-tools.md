This is not a how-to, but rather, a collection of notes on the topic.

### TL;DR:
Apple's installer may not do what you expect when installing an older munkitools package on top of a newer install.

### Details
Apple's installer has some undocumented/underdocumented features around package installs that include frameworks and app bundles.  
The munkitools packages for version 4 through 6 contain a Python framework, and several application bundles (Managed Software Center being the most obvious example).
When installing an older version of the munkitools package on top of a newer install, the Python framework and GUI apps may not be properly downgraded, leading to unexpected issues and behavior.

#### Example: Downgrading from 6.5

If you install a version of the Munki tools that contains the Python 3.12 framework (say, Munki 6.5.x), and then later attempt to downgrade by installing an older version of the Munki tools (say, Munki 6.4.2.4634) that contains a Python 3.10 (or earlier) framework, `/usr/local/munki/munki-python` will be broken.

Apple's installer will leave the `Versions/3.12` directory in the "downgraded" Python framework, and `Versions/Current` will point to `Versions/3.12`. The `/usr/local/munki/munki-python` symlink will be pointing to `Python.framework/Versions/Current/bin/python3`, which is now the Python 3.12 version of the interpreter. Several things will be broken.

The fix in this case would be to replace the `Python.framework/Versions/Current` symlink with one that points to `3.10`.

You'll also most likely find that Apple's installer has chosen not to downgrade any of the GUI apps (Managed Software Center, MunkiStatus, etc) to the versions included with the older package. This may or may not cause issues.

### General advice

If you need to downgrade, to get a clean result, it's probably best to completely remove the Munki tools (See https://github.com/munki/munki/wiki/Removing-Munki) and then install the older version you want. It might be difficult-to-impossible to do this with Munki itself, so plan and test accordingly.