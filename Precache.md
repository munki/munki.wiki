pkginfo files can contain an optional `precache` key.

Normally, Munki will keep in its cache only the installers for items it has to install (managed installs, managed updates, or updates to user-selected optional installs).

The `precache` key allows Munki to download optional installs items that have not yet been installed and keep them cached locally until they are installed.

You might want to use the `precache` key if you have a particularly large installer for an optional install you want people to be install right away (without having to wait for it to download _after_ selection). For example, if you don't want to force your client machines to upgrade to the latest macOS version, but you want the upgrade to start almost right away if the user decides to do the upgrade.

Just keep in mind that disk space may become an issue if you have too many large `precache` items.
