## Munki 3

Munki 3 is currently under development. A release is currently expected in Summer 2017.

Code branch is available at https://github.com/munki/munki/tree/Munki3  
Run `./code/tools/make_munki_mpkg.sh` from the Munki3 branch to build an installer package from the current code.  
Prebuilt packages _may_ be found at: https://munkibuilds.org/_branches/Munki3/ 

### Testing

All the new features listed under [Munki 3 new features](#munki-3-new-features) are ready for testing. The more testing and feedback they get, the faster Munki 3 will be released.

You should test that existing clients work as expected when upgraded to Munki 3, but it's also important to test the newly-added features. Additionally, with the addition of plugin support for the command-line admin tools, be sure to test your admin workflows, as there is the chance of regressions.

There are no server-side/repo-side changes in Munki 3. You can test Munki 3 clients in an environment containing Munki 2 clients. In most cases, Munki 2 clients will ignore the new features in Munki 3. The major exception here is `startosinstall`/"Install macOS Sierra.app" support. Munki 2 clients will not attempt to install these, but won't exactly ignore them, either: they will report errors for these items if they are in their managed_installs.

You probably should exercise a bit more caution when testing the command-line admin tools in Munki 3: like any tool that can create, edit and delete data, they have the potential of making undesirable changes to the contents of your Munki repo(s). Make sure you have good backups of your Munki repo(s) (which is good advice in any case).

#### Self-contained testing with virtual machines

It's possible to set up a local Munki repo on a testing machine (or even your daily driver) using the [Demo Setup](https://github.com/munki/munki/wiki/Demonstration-Setup). You can then use one or more macOS virtual machines (maybe even via the new "free" Parallels Desktop Lite on the Mac App Store) and point them to the host machine as the Munki server. (I suppose you could even set up a VM as the Munki server if you wished.) This testing method is very convenient and powerful, since you can take advantage of VM snapshots to quickly revert machines to a prior state to repeat certain tests.

### Munki 3 new features:

* "Native" support for macOS installation applications (Like "Install macOS Sierra.app"). See https://github.com/munki/munki/wiki/startosinstall-notes

* Support for authorized restarts. 
  This requires some launchd changes that will require a restart when upgrading from Munki 2.x to 3.x. See [[Authorized Restarts]].

* Notification Manager notification support.
  This requires some launchd changes that will require a restart when upgrading from Munki 2.x to 3.x.  
  See [[Notification Center Support]].

* Repo plugin support contributed by Centrify.
  Allows the creation of plugins to enable the Munki command-line tools to work with cloud-based repos, or repos not available via traditional file paths, or to add additional capabilities/actions when working with a file-based repo.
There are a couple of sample/demonstration plugins included: a GitFileRepo plugin for better integration with Git repos, and a MWA2APIPlugin as an example of working with a repo that doesn't have direct filesystem access.  
See [[Repo Plugins]].

* Auto-removal of optionally-installed applications that have not been used in an admin-specified time period.  
  See [[Removal of Unused Software]].

* Support for a new "Featured" psuedo-category to be used with Managed Software Center. Items can be added to a list of "featured\_items" in a manifest. If there are optional installs that are also in the list of "featured\_items", the display of All optional installs in MSC app will be replaced by a display of Featured items.  
  See [Featured Items](Featured-Items-in-Managed-Software-Center).

* Support for allowing the install of packages signed with untrusted or expired certificates.  
  See [[Allowing Untrusted Packages]].

* A major refactoring of the code base, which should make it easier to add additional features in the future, but also risks introducing some regressions.


### Features removed in Munki 3:

* Support for 10.6 and 10.7. No intentional breakage just yet, but no testing will be done on these OS versions and no 10.6 and 10.7 specific fixes are likely. (Recent testing I've done has shown there are some issues with the current MSC.app under 10.6.8 that no-one has reported to me, so I'm inclined to suspect that very, very few people are still using Munki with 10.6.8 in any significant capacity.)

### Not planned at this time:

- Removing support for http (and enforcing https only)
- Enforcing Apple Transport Security by default
- Removing the 'http://munki' bootstrapping default
- Support for code signing catalogs and manifests
- Certificate pinning
- Changing bundle and launchd identifiers from com.googlecode.munki.* to anything else
- Bundling Python and PyObjC
- Merging in the functionality of [munki-facts](https://github.com/munki/munki-facts)
- Moving the Munki command-line tools out of /usr/local/munki and to some other location.