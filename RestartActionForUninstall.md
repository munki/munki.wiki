Munki 7.4b2 adds support for a new `RestartActionForUninstall` key in pkginfos.

This key takes the same string values as the existing [`RestartAction`](RestartAction) key. It it useful in two scenarios:

1) Installing an item requires a restart, but uninstalling the item does not.  
  In this case, you'd add
```xml
<key>RestartActionForUninstall</key>
<string>None</string>
```
  to the pkginfo.

2) Installing an item does not require a restart, but uninstalling the item does.  
  In this case, you'd add
```xml
<key>RestartActionForUninstall</key>
<string>RequireRestart</string>
```
  to the pkginfo.

If this key is not present, the value for `RestartAction` (if it exists) will be used for uninstalls as well as for installs.

`makepkginfo` and `munkiimport` have been updated to accept a new `--RestartActionForUninstall` option. Again, this takes the same values as the previously existing `--RestartAction` option.