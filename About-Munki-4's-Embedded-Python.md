## Embedded Python in Munki 4

Munki 4 embeds its own Python 3 framework and does not rely on Apple's Python installation.

The included framework is created via this [tool](https://github.com/gregneagle/relocatable-python). The Python framework it builds is based on Python.org's 3.7.4 release, and adds PyObjC, xattr, and six to the installed Python modules.

The "embedded" Python framework is installed by default to `/usr/local/munki/Python.framework`.

The command-line tools have their "she-bang" line as `#!/usr/local/munki/python`. `/usr/local/munki/python` is a symlink to `Python.framework/Versions/3.7/bin/python3`.

This arrangement has a few implications.

If you have your own customized Python 3 you'd like Munki to use, you can replace the symlink at `/usr/local/munki/python` with one pointing to your own Python. You could also decide then to not install Munki's embedded Python at all. Munki's embedded Python is a optional component package within the Munkitools distribution package.

Although this is not recommended, you can also run Munki 4 under Apple's Python 2 -- just replace the `/usr/local/munki/python` symlink with one pointing to `/usr/bin/python` or even `/System/Library/Frameworks/Python.framework/Versions/2.7/bin/python`. Since Munki's Python code has been updated to be compatible with both Python 2 and 3, this works in theory, but there has not been a lot of testing of the updated code against's Apple's Python 2.

#### Repo plugins and middleware
If you use custom [[Repo Plugins]] or [[Middleware]], do not upgrade to Munki 4 until you have verified these plugins are compatible with Python 3 and Munki 4.