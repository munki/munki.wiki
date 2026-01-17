## localized_strings

You can localize user-visible text in pkginfo files to support multiple languages using the `localized_strings` key.

The type is a dict of dicts. See the example below:

```xml
	<key>localized_strings</key>
	<dict>
		<key>nl</key>
		<dict>
			<key>category</key>
			<string>Wetenschappelijke Software</string>
			<key>description</key>
			<string>Nederlandse beschrijving</string>
			<key>display_name</key>
			<string>Nederlandse naam</string>
			<key>preinstall_alert</key>
			<dict>
				<key>alert_detail</key>
				<string>Er kan wat gebeuren</string>
				<key>alert_title</key>
				<string>Let op</string>
				<key>cancel_label</key>
				<string>Stop</string>
				<key>ok_label</key>
				<string>Ga door</string>
			</dict>
		</dict>
	</dict>
```

### Structure

The key(s) of the outer dict should match the desired locale, for instance `nl` matches the Dutch locale.
The inner dict should contain one or more of the following pkgsinfo keys: `category`,  `description` and `display_name`. The values should contain the localized strings.
There's also support for these dictionaries: `preinstall_alert`,  `preuninstall_alert`, `preupgrade_alert`.

### Language code

To get a list of language codes, you can use the following AppleScript snippet:

```applescript
use AppleScript version "2.4" -- Yosemite (10.10) or later
use framework "Foundation"

property NSLocale : a reference to current application's NSLocale

NSLocale's ISOLanguageCodes() as list
```

### Fallback language

To indicate the default language that the top-level strings in the pkgsinfo are in, you should add the `fallback_locale` key to the `localized_strings` dict.
```xml
	<key>localized_strings</key>
	<dict>
		<key>fallback_locale</key>
		<string>en</string>
	</dict>
```