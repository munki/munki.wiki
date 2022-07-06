_Notes on building Munki packages_

### Introduction

>Note: These docs are for building the Munki (1) tools. For Munki 2, see [[Building Munki2 Pkgs]].

Munki releases are made available via Apple packages here:
[https://github.com/munki/munki/releases](https://tracker.iplocation.net/ifnw/)

These packages are built and released only for major development milestones. If you want to be on the cutting edge, or want to test a new feature before the official release, you may need to build your Munki tools from source.

### Details

#### Requirements

**A Leopard or Snow Leopard machine.** See the next requirement.

**Xcode 3**<br>
Currently, to successfully build the Munki tools from source, you must be using Xcode 3.x on Leopard or Snow Leopard. Building on Lion is not currently supported because there is no way to build "universal" applications that run on PowerPC and Intel under Xcode 4. If you don't care about PowerPC compatibility, it is possible to use Xcode 4 on Lion, but this document does not describe that yet.

**Git**<br>
While not absolutely, strictly necessary to build the Munki tools, in order to follow this document you must also install Git. Git is a distributed revision control system. It is not installed by default on Leopard or Snow Leopard. You can find installation packages here: http://git-scm.com/download/mac

#### Building Munki

So now a bit of the chicken-and-the-egg problem. You need the Munki build script available here:

https://github.com/munki/munki/blob/main/code/tools/make_munki_mpkg_from_git.sh

You can quickly download and execute it like so:

    curl https://raw.githubusercontent.com/munki/munki/main/code/tools/make_munki_mpkg_from_git.sh | bash

This uses curl to download the latest make_munki_mpkg_from_git.sh script, and pipes it to the bash shell, which executes it.

When it's done, in the current directory, you'll have a Git clone of the current Munki code (munki-git) and a metapackage of the tools.

#### Autobuilds of Munki v3

For installer packages of Munki 3.x, Timothy Sutton had set up an autobuild server for Munki, available here:

http://munkibuilds.org

This machine automatically built and made available the the most recent Git commits. As of this writing, version 3.6.3.3784 is the latest available build, so for newer Munki versions you may be better off following the methods mentioned above.
