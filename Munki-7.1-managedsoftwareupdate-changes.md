### Introduction

Information about changes to the behavior of `managedsoftwareupdate` in Munki 7.1.

### Details

In Munki 7.1, the behavior of `managedsoftwareupdate --installonly` and `managedsoftwareupdate --installwithnologout` has changed.

In releases of Munki prior to 7.1, these options would cause the install or removal of all pending updates, regardless of any running blocking applications or need for a logout or restart.

In Munki 7.1, blocking applications will cause `managedsoftwareupdate` to skip the attempted install or removal of an item, the same as for `managedsoftwareupdate --auto` runs. `managedsoftwareupdate --installwithnologout` is triggered when a user uses Managed Software Center to install pending updates; admins generally should not use the `--installwithnologout` option.

Additionally, with this change, `managedsoftwareupdate --installonly` will no longer install/remove items that require a logout or restart

To put this another way -- in Munki 7.1, `managedsoftwareupdate --installonly` may not install or remove all of the pending updates.

This change makes it possible for Managed Software Center to allow users to skip items that have blocking applications, and install/remove the rest. It also makes running `managedsoftwareupdate --installonly` safer, as it won't (by default) install items that require a logout or restart, or items that have running blocking applications.

If you need the previous behavior (install everything, regardless of any running applications and regardless of RestartAction), you may add the `--force` flag: `managedsoftwareupdate --installonly --force`


