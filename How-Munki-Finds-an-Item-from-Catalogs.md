### Introduction

When `managedsoftwareupdate` runs, it downloads one or more manifests from the server. Those manifests may contain references to items to be installed:
```xml
<string>managed_installs</string>
<array>
    <string>Firefox</string>
    <string>GoogleChrome</string>
</array>
```
Manifests also have a list of catalogs to search. But there can be (and often are) multiple "Firefox" and/or "GoogleChrome" items (as examples) in your catalogs. You may have the newest version of an item in a "testing" catalog, and a previous version or versions in a "production" catalog. There may be separate items for Intel and Apple silicon. You may need to have an older version available because it is the last version that runs on an older macOS you still support. So Munki needs to be able to look at all of the items for a given name and decide which one is "applicable" to the current Mac. This page describes that process.

### Catalogs

When looking for detail for a given item, `managedsoftwareupdate` searches the catalogs in the manifests's list of catalogs:
```xml
<string>catalogs</string>
<array>
    <string>development</string>
    <string>testing</string>
    <string>production</string>
</array>
```
Catalogs are searched _in the order they are listed in the list of catalogs_. In other words, given the above example, `managedsoftwareupdate` will first search the "development" catalog. If it does not find an applicable item in that catalog, it proceeds to search the "testing" catalog, and so on.

This is important to understand, because this means that `managedsoftwareupdate` may not always find/consider the "highest" version of an item in your repo. If the development catalog contains item "Foo", version "2.0", and the production catalog contains item "Foo", version "3.0", `managedsoftwareupdate` will choose Foo-2.0 for install (if all the other checks pass). This behavior can be used to "lock" specific machines on an older version of software, by placing that older version in a special catalog, and ensuring that special catalog is earlier in the list of catalogs than whatever your standard/default/mainstream catalog is.

If `managedsoftwareupdate` finds items with the given name in a catalog, a message like this will appear in the log or verbose output:
> `Considering 3 items with name Foo from catalog production`

### Version sorting

`managedsoftwareupdate` finds a list of items matching the given name in a given catalog. It then sorts those in descending version order -- in other words, the highest version first, and the lowest version last (remember this is only for items within a single catalog). `managedsoftwareupdate` then considers each item in order, starting with the highest version.

### Installs vs removals

For removals, `managedsoftwareupdate` simply checks each item in order for "evidence" that it is installed (using some of the strategies [here](How-Munki-Decides-What-Needs-To-Be-Installed)). If there is evidence that the item is installed, then the current pkginfo is recorded for removal.

For installs (managed_installs, managed_updates, or optional_installs), further testing for "applicability" is done as listed below.

### Testing for 'applicability'

As it considers each item in turn, there are several keys that can act as "filters" to help Munki determine if a specific item is applicable for the current Mac:
- [`minimum_os_version`](#minimum_os_version)
- [`maximum_os_version`](#maximum_os_version)
- [`minimum_munki_version`](#minimum_munki_version)
- [`supported_architectures`](#supported_architectures)
- [`installable_condition`](#installable_condition)

All of these are considered if present.

#### minimum_os_version
The value of this key is a string like "10.15" or "15.5" or "26.0". If this key is present and the current Mac is running a version of macOS lower than the given minimum_os_version, the item is rejected, and `managedsoftwareupdate` moves on to the next item in the list (if any).

Related messages in the log or in the verbose output of `managedsoftwareupdate`:
> `Considering item Foo, version 1.0 with minimum os version required 26.0`  
> `Rejected item Foo, version 1.0 with minimum os version required 26.0. Our OS version is 15.7.2.`

#### maximum_os_version
If this key is present and the current Mac is running a version of macOS higher than the given maximum_os_version, the item is rejected, and `managedsoftwareupdate` moves on to the next item in the list (if any).

Related messages in the log or in the verbose output of `managedsoftwareupdate`:
> `Considering item Foo, version 1.0 with maximum os version required 15.99.`  
> `Rejected item Foo, version 1.0 with maximum os version required 15.99. Our OS version is 26.2.`

#### minimum_munki_version
If this key is present and the current Mac is running a version of Munki lower than the given minimum_munki_version, the item is rejected, and `managedsoftwareupdate` moves on to the next item in the list (if any). This is mainly useful when a new version of Munki is required to support a feature needed by the specific pkginfo. For example, an `installer_type` of "stage_os_installer" is supported only in Munki 6.0 or later. By marking the pkginfo for such an item with a `minimum_munki_version` of "6.0", you can prevent a client still running an older version of Munki from attempting to use this item (and failing).

Related messages in the log or in the verbose output of `managedsoftwareupdate`:
> `Considering item Foo, version 1.0 with minimum Munki version required: 6.0`  
> `Rejected item Foo, version 1.0 with minimum Munki version required 6.0. Our Munki version is 5.7.0.`

#### supported_architectures
The value for this key is an array of strings. Currently, the supported values for these strings are "x86_64" and "arm64", the same strings output by `/usr/bin/arch` or `/usr/bin/uname -m` on Intel Macs and Apple silicon Macs. (In the past, other values were supported when Macs could have 32-bit Intel or PowerPC processors.) If this key is present, and the processor architecture of the current Mac is not listed in `supported_architectures`, the item is rejected, and `managedsoftwareupdate` moves on to the next item in the list (if any).

Related messages in the log or in the verbose output of `managedsoftwareupdate`:
> `Considering item Foo, version 1.0 with supported architectures: ["arm64"]`  
> `Rejected item Foo, version 1.0 with supported architectures ["arm64"]. Our architecture is x86_64.`

#### installable_condition
This key's value is an NSPredicate string. It can be used to specify other requirements not covered by the above keys. If evaluating the predicate returns `false`, the item is rejected, and `managedsoftwareupdate` moves on to the next item in the list (if any). Learn more about installable_conditions [here](Pkginfo-Files#installable_condition).

Related messages in the log or in the verbose output of `managedsoftwareupdate`:
> `Rejected item Foo, version 1.0 with installable_condition machine_type == "laptop"`

### Final item selection

If all of the above tests pass, the currently-considered item is the one chosen for further processing for install (in the case of managed_installs, managed_updates, or optional_installs). Learn more about that process [here](How-Munki-Decides-What-Needs-To-Be-Installed).

Success messages:
> `Found Foo, version 1.0 in catalog production`

If after considering all the items it has found in a given catalog it does not find an item that is applicable for the current Mac, it proceeds to the next catalog in the list of catalogs. If it exhausts all provided catalogs without finding an applicable item, it treats this as an error. (You, the admin, have specified that `managedsoftwareupdate` must do something with "Foo" and yet it could not find any applicable item "Foo".)

Failure messages:
> `No applicable item found for name 'Foo'`  
> `Could not process item Foo for install. No pkginfo found in catalogs: ["testing", "production"]`  
> `Could not process item Foo for update. No pkginfo found in catalogs: ["testing", "production"]`  
> `Could not process item Foo for removal. No pkginfo found in catalogs: ["testing", "production"]`

