### Introduction

Upgrading to Munki 3 is easy. You don't have to make any changes on your server if you don't want to.
Later, if you add Munki 3-specific data to your Munki server, any clients running Munki 1 or 2 will simply ignore the extra data. Munki 1, 2, and 3 clients can co-exist and use the same server.

### Details

- Start by upgrading your admin workstation to Munki 3. You'll need the updated Munki 3 admin tools to be able to import "Install macOS.app" applications, and to take advantage of repo plugins if you want to run your Munki repo in the cloud.
- Next, upgrade a few clients with the Munki 3 tools. See [here](https://github.com/munki/munki/releases) for the latest versions.
- Munki (2) can install the Munki 3 tools. Just import them as you would previous versions of Munki.
- If you use [AutoPkg](https://github.com/autopkg/autopkg) (and you should) add the autopkg/recipes repo and use the munkitools3.munki recipe to import the new tools into your Munki repo.
- Start using the new features!
