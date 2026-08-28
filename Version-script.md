(New in Munki 7)

### Introduction
pkginfo items may now contain the key `version_script`.

The expected value for this key is a string, containing a script that outputs the version number of a currently-installed version of the software, or an empty string (or exits non-zero) if the software is not currently installed. This is a new mechanism Munki can use to determine whether or not an item needs to be installed (or updated). Since it returns a version number, Munki can use its existing version number comparison logic. In most cases, using a `version_script` (if possible) will be superior to using an [`installcheck_script`](How-Munki-Decides-What-Needs-To-Be-Installed#install-check-script).

### Example
```xml
<key>version_script</key>
<string>#!/bin/sh

/usr/local/munki/managedsoftwareupdate -V
</string>
```

### Security considerations
Since `managedsoftwareupdate` runs as root, the `version_script` will also run with root privileges. If you call a binary or tool as root, and that binary or tool is compromised, you could be running malicious code as root. Consider using `su` to drop privileges. The above example could be re-written as:
```xml
<key>version_script</key>
<string>#!/bin/sh

/usr/bin/su -m nobody -c "/usr/local/munki/managedsoftwareupdate -V"
</string>
```
This causes the script to run the `managedsoftwareupdate` as the `nobody` user when getting version info.

### Adding output for when an item is not installed
If you have a rather complicated version_script (with several checks) and want to `echo` or `print()` why the item is not installed when one of the checks fails, you cannot simply include something like
```bash
echo "Launch daemon $launch_daemon not loaded, so not installed"
exit 1
```
Even though Munki will consider the item not installed (due to the non-zero exit code), the `echo` statement itself won't show in `managedsoftwareupdate -vvv` output.

Instead, you'll see something like
```bash
    Version script error 1: 

    NAMEOFITEM does not appear to be installed, so no managed updates.
```
If you want the output to show, you should do something like this:
```bash
echo "Launch daemon $launch_daemon not loaded, so not installed" >&2
exit 1
```
which will output something like
```bash
    Version script error 1: Launch daemon NAMEOFLAUNCHDAEMON not loaded, so not installed

    NAMEOFITEM does not appear to be installed, so no managed updates.
```
If you want to do this with a Python script, you'd `import sys`, and then do:
```python
    print(f"Launch daemon {launch_daemon} not loaded, so not installed", file=sys.stderr)
```