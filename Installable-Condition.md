### installable_condition

This key takes a string in the NSPredicate format, and is an expression that must evaluate true for the package to be considered "installable" on the host. It can be used to support more sophisticated macOS version requirements than can be provided by the `minimum/maximum_os_version keys`, but can take advantage of any built-in conditions provided by Munki (`machine_type`, `machine_model`, etc.) or admin-provided conditions.

A couple scenarios where this may be useful:

- you want to specify specific hardware/software requirements for a package to prevent it being installed on systems that are incompatible
- you have a support package that has at least two versions for different configurations (for example, one for desktops and one for laptops), and you want to be able to give them the same name to simplify your manifests

This is only a filtering mechanism; Munki does *not* use this expression to determine whether an item is installed or should be installed. If an installable_condition evaluates as false, a warning will be logged on the client in similar fashion to a minimum_os_version that's not satisfied.

For more examples on conditional items in the context of manifests, see [[Conditional Items]].

Here's an example that specifies that a package requires a minimum macOS version of 10.7.5 *or* 10.8.2:

```xml
    <key>installable_condition</key>
    <string>(os_vers BEGINSWITH "10.7" AND os_vers_patch &gt;= 5) OR (os_vers BEGINSWITH "10.8" AND os_vers_patch &gt;= 2)</string>
```

...or a more succinct version that would evaluate true as long as the version is between 10.7.5-10.7.9 or 10.8.2-10.8.9 inclusively:

```xml
    <key>installable_condition</key>
    <string>os_vers MATCHES '10\.(7\.[5-9]|8\.[2-9])'</string>
```

**Note**: while `installable_condition` can use built-in conditions and while `catalogs` is a built-in condition, `catalogs` cannot be used as part of a pkginfo's `installable_condition`. If you'd like to use date-related gradual rollouts in `installable_condition`, you should look into an [admin-provided condition](https://github.com/munki/munki/wiki/Conditional-Items#admin-provided-conditions) and some kind of "shard" [Munki Fact](https://github.com/munki/munki-facts) ([example here](https://github.com/poundbangbash/munki-facts-conditions/blob/master/facts/shard.py)).