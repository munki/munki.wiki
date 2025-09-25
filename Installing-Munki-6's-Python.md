### Introduction
Munki 7 no longer includes a Python interpreter. If you have scripts or other tools that currently depend on Munki's Python, and you have not yet had time to update them or replace them with alternatives that do not depend on Munki's Python, you might be looking for a way to continue to use Munki 6's Python for a limited time as you address these dependencies.

Clients that are upgraded from Munki 6 to Munki 7 will _not_ have Munki's Python removed, but machines that have never had a previous version of Munki installed won't have the Python from Munki unless you do extra work.

Here is a method to create an Apple package that installs Munki 6's Python.

### Steps
1. Download the installer package for a recent release of Munki 6. The following steps are for the Munki 6.7 release.  
2. Assuming the download is in `~/Downloads`, at the command line:
```
% cd ~/Downloads
% pkgutil --expand munkitools-6.7.0.4731.pkg munkitools_expanded
```
This creates a new directory in `~/Downloads`, containing the expanded contents of the `munkitools-6.7.0.4731.pkg` distribution package. You can view the contents of that new directory like so:
```
% ls munkitools_expanded
Distribution                    munkitools_app.pkg              munkitools_python.pkg
munkitools_admin.pkg            munkitools_core.pkg
munkitools_app_usage.pkg        munkitools_launchd.pkg
```
3. Flatten the munkitools_python.pkg into a new component package:
```
% pkgutil --flatten munkitools_expanded/munkitools_python.pkg munkitools_python.pkg
```
This creates a new component package named "munkitools_python.pkg" in your current working directory (in this example, `~/Downloads`)

4. You can now install this package, or import it into your Munki repo to assign to machines.
```
% sudo installer -pkg munkitools_python.pkg -target /
```
```
% munkiimport munkitools_python.pkg
```

### Additional info
- The Python package you create this way will not be signed or notarized.
- If you start with the signed package, the package you create **will** install a signed Python interpreter.
- munki-python will never be updated past 3.12.2, so if you need a Python interpreter long-term, you'll need to investigate other options.
- Another (possibly more complex/difficult) approach would be to install the _unmodified_ munkitools 6.7 package with a ChoiceChangesXML file that caused `/usr/sbin/installer` to install only the Python component.