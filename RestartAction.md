`RestartAction` is a pkginfo key that tells Munki that a logout or restart is required after the item is installed. If a user is logged in, any items with a `RestartAction` other than "None" will cause Managed Software Center to prompt for confirmation to install. If the user confirms the install (or removal), the user is logged out before the install or removal proceeds. After the install/removal session is complete, if one or more of the items were marked as requiring a restart, Munki will then restart the Mac.

`makepkginfo/munkiimport` will extract the RestartAction from an Apple installer package and include it in the pkginfo, so you rarely need to manually create or specify this value.

If you have an item installed by a method other than Apple package, and it needs a logout or restart, you will have to specify this key manually.

Note that Apple packages technically can have values like "RecommendRestart" and "RequireShutdown", but for items you decide to manually specify a RestartAction, you should confine your choices to "RequireRestart" and "RequireLogout".


```xml
    <key>RestartAction</key>
    <string>RequireRestart</string>
```

```xml
    <key>RestartAction</key>
    <string>RequireLogout</string>
```

> [!NOTE]
> The name "RestartAction" and the possible keys come from Apple.  
> `/usr/sbin/installer -query RestartAction -pkg <some.pkg>` will return one of the following:  
>     None  
>     RecommendRestart  
>     RequireLogout  
>     RequireRestart  
>     RequireShutdown

A non-existent `RestartAction` and a `RestartAction` of "None" are equivalent.

If an Apple package actually requires a logout or restart, and you "override" the value in the pkginfo, the user experience will be poor: the item will be installed (possibly in the background without user notification) and then a logout or restart will be triggered. So for Apple packages, think of this key as giving a hint to Munki to:
1) _Not_ attempt to install the item unattended
2) Warn the user a logout or restart is required

Items with a `RestartAction` other than None cannot be marked for `unattended_install` or `unattended_uninstall`.

The `RestartAction` applies to both install and uninstall (if supported). There is currently (up through Munki 7.3) no way to tell Munki an item needs a restart upon install, but not upon removal, or vice-versa. (But Munki 7.4 will add support for this: see [[RestartActionForUninstall]].)
