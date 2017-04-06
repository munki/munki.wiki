## Munki 3

Munki 3 is currently under development. There is no projected release date at this time.

Code branch is available at https://github.com/munki/munki/tree/Munki3  
Run `./code/tools/make_munki_mpkg.sh` from the Munki3 branch to build an installer package from the current code.  
Prebuilt packages _may_ be found at: https://munkibuilds.org/_branches/Munki3/ 

### Testing

All the new features listed under [Munki 3 new features](#munki-3-new-features) are ready for testing. The more testing and feedback they get, the faster Munki 3 will be released.

### Munki 3 new features:

* "Native" support for macOS installation applications (Like "Install macOS Sierra.app"). See https://github.com/munki/munki/wiki/startosinstall-notes

* Support for authorized restarts. See [[Authorized Restarts]].

* Repo plugin support contributed by Centrify.
  Allows the creation of plugins to enable the Munki command-line tools to work with cloud-based repos, or repos not available via traditional file paths, or to add additional capabilities/actions when working with a file-based repo.
There are a couple of sample/demonstration plugins included: a GitFileRepo plugin for better integration with Git repos, and a MWA2APIPlugin as an example of working with a repo that doesn't have direct filesystem access.  
See [[Repo Plugins]].

* Auto-removal of optionally-installed applications that have not been used in an admin-specified time period.  
  See [[Removal of Unused Software]].

* Notification Manager notification support.
  This requires some launchd changes that will probably require a restart when upgrading from Munki 2.x to 3.x.  
  See [[Notification Center Support]].

* Support for a new "Featured" psuedo-category to be used with Managed Software Center. If there are optional installs that are marked as "Featured", the display of All optional installs in MSC app will be replaced by a display of Featured items.  
  See [Featured Items](Featured-Items-in-Managed-Software-Center).

* Support for allowing the install of packages signed with untrusted or expired certificates.  
  See [[Allowing Untrusted Packages]].

* A major refactoring of the code base, which should make it easier to add additional features in the future.


### Features removed in Munki 3:

* Support for 10.6 and 10.7. No intentional breakage just yet, but no testing will be done on these OS versions and no 10.6 and 10.7 specific fixes are likely. (Recent testing I've done has shown there are some issues with the current MSC.app under 10.6.8 that no-one has reported to me, so I'm inclined to suspect that very, very few people are still using 10.6.8 in any significant capacity.)


### Other possible changes:

* Merging in the functionality of [munki-facts](https://github.com/munki/munki-facts)

* Moving the bulk of Munki code out of /usr/local/munki and to some other location, likely under /Library. This definitely will require launchd changes that will require a restart. If this happens, it's likely the /usr/local/munki directory will still exist, but will be populated with symlinks pointing to the new home for the tools. This will mitigate against having virtually all the existing documentation becoming very wrong and will also help third-party scripts and tools that expect the Munki tools and libs to be under /usr/local/munki.  
So why even do this? The Homebrew installer stomps on everything under /usr/local, changing ownership (and mode?) It's unfortunate that a single vendor's badly-behaved product is having us contemplate such a disruptive change.  
_(Update: it appears Homebrew has addressed this behavior in their installer. This makes this move less needed.)_

### Not planned at this time:

- Removing support for http
- Enforcing Apple Transport Security by default
- Removing the 'http://munki' bootstrapping default
- Support for code signing catalogs and manifests
- Certificate pinning
- Changing identifiers from com.googlecode.munki.* to anything else
- Bundling Python and PyObjC