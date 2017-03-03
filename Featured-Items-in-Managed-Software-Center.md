## About Featured Items

Support for Featured Items in Managed Software Center will be added in a future release of Munki.

### Overview

Managed Software Center will display "Featured" items if there are any in the list of optional installs. If there are any "Featured" items, it replaces the "All Items" view.

### Implementation

Add
```xml
	<key>featured</key>
	<true/>
```
to the pkginfo for one or more items that will be made available via optional_installs to make use of this feature.

### Localization notes

The "Featured items" label and "Featured" category label will need to be localized into the languages supported by Managed Software Center. ("Featured items" could also be "Featured software" if that translates more clearly.)