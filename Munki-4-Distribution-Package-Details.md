The Munki 4 distribution package contains several components. Separating the install into these components allows two things that would not be possible if there were a single component:

1. Admin can choose which components to install, perhaps not installing components they do not intend to use.
1. Munki can upgrade itself often without requiring a restart. (See [[Updating Munki Tools]])

| Component             | Identifier                | Notes                                   |
| ----------------------|---------------------------|-----------------------------------------|
| Munki core tools      | com.googlecode.munki.core | Munki's core code and command-line tools |
| Munki admin tools     | com.googlecode.munki.admin | Munki's command-line administration tools |
| Managed Software Center | com.googlecode.munki.app | Munki's user-facing GUI apps and supporting files. |
| Munki launchd agents | com.googlecode.munki.launchd | Munki's LaunchDaemons and LaunchAgents. Requires a restart. |
| Munki app usage monitoring tool | com.googlecode.munki.app_usage | Munki app usage monitoring tool and launchdaemon. If installed Munki can use data collected by this tool to automatically remove unused software. |
| Munki embedded Python | com.googlecode.munki.python | Munki's own Python 3 interpreter. Selected by default. |
| System Python link | com.googlecode.munki.no_python | If you deselect Munki's Python for install, this option becomes available to configure Munki to use Apple's included Python. |

These choices can be seen if you choose to customize a manual install:

![](https://github.com/munki/munki/wiki/images/munkitools4_pkg.png)

