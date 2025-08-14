> **NOTE:**  
> In an earlier design of Managed Software Center, icons for Software, Categories, My Items, and Updates were along the top of the window in a toolbar, and there was a sidebar in the main web view. Admins could customize this "sidebar" by providing a custom `sidebar_template.html` in client customization resources (see https://github.com/munki/munki/wiki/Client-Customization#sidebar_templatehtml-example).

> Munki 5.2 moved the content displayed in a sidebar to a strip directly below the banner images. But the HTML template file kept its original name (`sidebar_template.html`) so as not to break existing customizations.

> At the same time the former sidebar content got moved, the icons for Software, Categories, My Items, and Updates moved from a "toolbar" positioning to a new macOS sidebar on the leading side of the window, to match a redesign of the App Store app.

> The term "sidebar" in the rest of this page refers to the macOS-style sidebar on the leading side ("left" for left-to-right languages) of the window.

### Introduction

Managed Software Center in Munki 7 supports customization of the sidebar. Prior to Munki 7, there were four static items in the sidebar:
  - Software
  - Categories
  - My Items
  - Updates

Clicking on any of these items caused specific views to be displayed in Managed Software Center.

In Munki 7 (as of beta 9), admins can customize this sidebar.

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
			<string>munki://categories>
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
  - `title` - string - The title or label for the item
  - `icon` - string - The name of the icon for the item. Valid values include the included images named "AllItemsTemplate", "CategoriesTemplate", "MyStuffTemplate", and "UpdatesTemplate", or, more usefully for custom items, the name of any SFSymbols icon. (The use of SFSymbols limits the customization feature to macOS 11 and later)
  - `page`: a URL to the page to be displayed. You may use munki:// URLs to display specific MSC views, or you can link to any external http/https page. It's the admin's responsibility to ensure the http/https page looks and behaves appropriately in the MSC web view (MSC is not a full web browser).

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



