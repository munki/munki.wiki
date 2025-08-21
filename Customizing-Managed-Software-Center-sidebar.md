(New in Munki 7)

> **NOTE:**  
> In an earlier design of Managed Software Center, icons for Software, Categories, My Items, and Updates were along the top of the window in a toolbar, and there was a sidebar in the main web view.  
>  
> <img width="600" alt="Managed Software Center image" src="https://github.com/user-attachments/assets/1181acdb-2942-4906-975b-e27f52b50c44" />  
>  
> Admins could customize this "sidebar" by providing a custom `sidebar_template.html` in client customization resources (see https://github.com/munki/munki/wiki/Client-Customization#sidebar_templatehtml-example).
> 
> Munki 5.2 moved the content displayed in the "sidebar" to a strip directly below the banner images. But the HTML template file kept its original name (`sidebar_template.html`) so as not to break existing customizations.
>
> At the same time the former "sidebar" content got moved, the icons and labels for Software, Categories, My Items, and Updates moved from a "toolbar" positioning at the top of the window to a new macOS sidebar on the leading side of the window, to match a redesign of the App Store app.
>
> The term "sidebar" in the rest of this page refers to the macOS-style sidebar on the leading side ("left" for left-to-right languages) of the window.

### Introduction

Managed Software Center in Munki 7 supports customization of the sidebar. Prior to Munki 7, there were four static items in the sidebar:
  - Software
  - Categories
  - My Items
  - Updates

Clicking on any of these items causes specific views to be displayed in Managed Software Center.

In Munki 7 (as of beta 9), the sidebar still defaults to those four items, but now admins can customize the items.

<img width="800" alt="Managed Software Center 7 image" src="https://github.com/user-attachments/assets/93b84852-ccf3-4e23-9b71-6d0a3de52075" />

Customization information can be in one of two places:
  - Munki's preferences (which includes preferences delivered via configuration profile)
  - A client customization archive file (https://github.com/munki/munki/wiki/Client-Customization)

### CustomSidebarItems

Sidebar customization information takes the form of a standard Apple plist item. Here's the plist XML for the default sidebar items:
```xml
	<key>CustomSidebarItems</key>
	<array>
		<dict>
			<key>icon</key>
			<string>AllItemsTemplate</string>
			<key>page</key>
			<string>munki://category-all</string>
			<key>title</key>
			<string>Software</string>
		</dict>
		<dict>
			<key>icon</key>
			<string>CategoriesTemplate</string>
			<key>page</key>
			<string>munki://categories</string>
			<key>title</key>
			<string>Categories</string>
		</dict>
		<dict>
			<key>icon</key>
			<string>MyStuffTemplate</string>
			<key>page</key>
			<string>munki://myitems</string>
			<key>title</key>
			<string>My Items</string>
		</dict>
		<dict>
			<key>icon</key>
			<string>UpdatesTemplate</string>
			<key>page</key>
			<string>munki://updates</string>
			<key>title</key>
			<string>Updates</string>
		</dict>
	</array>
```

`CustomSidebarItems` is an array of dictionaries. Each dictionary defines a single sidebar item. There are three required keys, all of which specify strings:
  - `title`: string - The title or label for the item
  - `icon`: string - The name of the icon for the item. Valid values include the included images named "AllItemsTemplate", "CategoriesTemplate", "MyStuffTemplate", and "UpdatesTemplate", or, more usefully for custom items, the name of any SFSymbols icon. (The use of SFSymbols limits the customization feature to macOS 11 and later)
    - Specific SFSymbols have their own macOS version requirements as well, so be sure to only include SFSymbols that are available in the oldest version of macOS you have in your environment. (IOW, not all SFSymbols are available in all versions of macOS)
  - `page`: string - a URL to the page to be displayed. You may use munki:// URLs to display specific MSC views, or you can link to any external http/https page. It's the admin's responsibility to ensure the http/https page looks and behaves appropriately in the MSC web view (MSC is not a full web browser).

There is one optional key: `localized_strings`.

### Localized strings

If you support users in multiple languages, you can provide titles and web pages in multiple languages.
```XML
		<dict>
			<key>icon</key>
			<string>book.pages</string>
			<key>localized_strings</key>
			<dict>
				<key>de</key>
				<dict>
					<key>page</key>
					<string>https://google.de</string>
					<key>title</key>
					<string>Meine Webseite</string>
				</dict>
				<key>en</key>
				<dict>
					<key>page</key>
					<string>https://google.com</string>
					<key>title</key>
					<string>My Homepage</string>
				</dict>
			</dict>
			<key>page</key>
			<string>https://google.com</string>
			<key>title</key>
			<string>My Homepage</string>
		</dict>
```
The above example demonstrates localized titles and pages for English and German. `localized_strings` is a dictionary of dictionaries. Each key should be a language code. The dictionary for each language code can contain keys for `title` and/or `page` with localized strings for the given language. Note that MSC has no way of knowing what language the "top level" `page` and `title` keys are in, so it's good practice to repeat those keys inside the `localized_strings` dictionary under the correct language key.

### Deploying the customization

The `CustomSidebarItems` key (and value) can be deployed to clients in one of two ways:

#### Preferences

You can add this key and value to the ManagedInstalls preferences; either in the local file at `/Library/Preferences/ManagedInstalls.plist`, or by including it in a configuration profile. 

For local testing, it's easy to just add it to the local `/Library/Preferences/ManagedInstalls.plist` file. An example:

```
defaults write /Library/Preferences/ManagedInstalls.plist CustomSidebarItems '
<array>
    <dict>
        <key>title</key>
        <string>Software</string>
        <key>icon</key>
        <string>star</string>
        <key>page</key>
        <string>munki://category-all</string>
    </dict>
    <dict>
        <key>title</key>
        <string>Apple</string>
        <key>icon</key>
        <string>desktopcomputer</string>
        <key>page</key>
        <string>https://apple.com</string>
    </dict>
    <dict>
        <key>title</key>
        <string>Google</string>
        <key>icon</key>
        <string>book.pages</string>
        <key>page</key>
        <string>https://google.com</string>
    </dict>
    <dict>
        <key>icon</key>
        <string>MyStuffTemplate</string>
        <key>page</key>
        <string>munki://myitems</string>
        <key>title</key>
        <string>My Items</string>
    </dict>
    <dict>
        <key>title</key>
        <string>Updates</string>
        <key>icon</key>
        <string>square.and.arrow.down</string>
        <key>page</key>
        <string>munki://updates</string>
    </dict>
</array>'
```

#### Client configuration resources

You can also deploy the `CustomSidebarItems` configuration by including a plist file in a custom client configuration archive like those described [here](Client-Customization).
You'd add a plist named exactly "sidebar.plist" at the top level of the archive. Note the file must be a valid plist file and not just a text file containing a plist fragment. An example:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>CustomSidebarItems</key>
	<array>
		<dict>
			<key>icon</key>
			<string>AllItemsTemplate</string>
			<key>page</key>
			<string>munki://category-all</string>
			<key>title</key>
			<string>Software</string>
		</dict>
		<dict>
			<key>icon</key>
			<string>desktopcomputer</string>
			<key>page</key>
			<string>https://portal.manage.microsoft.com/devices/c319a32f-6f50-48c1-b1ca-953b42178648</string>
			<key>title</key>
			<string>My Device</string>
		</dict>
		<dict>
			<key>icon</key>
			<string>questionmark.circle</string>
			<key>page</key>
			<string>https://portal.manage.microsoft.com/helpdesk</string>
			<key>title</key>
			<string>Helpdesk</string>
		</dict>
		<dict>
			<key>icon</key>
			<string>book.pages</string>
			<key>page</key>
			<string>https://umb.ch</string>
			<key>title</key>
			<string>My Homepage</string>
		</dict>
		<dict>
			<key>icon</key>
			<string>UpdatesTemplate</string>
			<key>page</key>
			<string>munki://updates</string>
			<key>title</key>
			<string>Updates</string>
		</dict>
	</array>
</dict>
</plist>
```

The customization archive can contain _only_ the plist:

```
% unzip -l site_default.zip
Archive:  site_default.zip
  Length      Date    Time    Name
---------  ---------- -----   ----
     1601  08-14-2025 10:13   sidebar.plist
---------                     -------
     1601                     1 file
```

or it can contain additional customization resources as described [here](Client-Customization):

```
% unzip -l site_default.zip 
Archive:  site_default.zip
  Length      Date    Time    Name
---------  ---------- -----   ----
        0  08-14-2025 13:33   resources/
   104982  08-14-2025 13:33   resources/branding.png
   232535  08-14-2025 13:33   resources/branding1.png
    61665  08-14-2025 13:33   resources/branding2.png
        0  08-14-2025 13:33   templates/
      281  08-14-2025 13:33   templates/footer_template.html
     1580  08-14-2025 13:33   templates/showcase_template.html
     1628  08-14-2025 13:33   templates/sidebar_template.html
     1601  08-14-2025 13:33   sidebar.plist
---------                     -------
   404272                     9 files
```

(Note the presence of `templates/sidebar_template.html`, which customizes the strip of links between the banner images and the software items. This was previously styled as a sidebar of links in the web view.)