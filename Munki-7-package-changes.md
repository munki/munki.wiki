### Introduction
When compared to the distribution package for Munki 6, the Munki 7 package has some changes in included components.

### New component packages
  - `com.googlecode.munki.libs` -- on macOS 10.15 and macOS 11, this package installs a Swift runtime dynamic library needed for some of the Munki command-line tools. In a Munki pkginfo for this release, you should mark that receipt as optional, since it is not installed on macOS 12 and later.
  - `com.googlecode.munki.pythonlibs` -- a component package that installs the Python libraries used by Munki 6.7 (aka "munkilib"). This is intended as a transition aid. The intention would be for Munki admins to identify other scripts and tools that depend on code in munkilib and work to eliminate them. Some other products that have known dependencies: Sal, sal-scripts, AutoPkg. A future release of Munki will remove this component package.

### Removed component package
  - `com.googlecode.munki.python` -- Munki 7 no longer installs a Python interpreter. If you upgrade from Munki 6 to Munki 7, the existing munki-python interpreter will remain present, but new deployments will not have munki-python. See [[Python removal]] and [[Installing Munki 6's Python]] for more information.