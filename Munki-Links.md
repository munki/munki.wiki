_Documentation on munki:// links_

### Details

Managed Software Center supports a custom protocol: munki://

You can use this to link to specific pages and items within Managed Software Center, perhaps from an internal documentation page.

Some possibly useful links:

`munki://category-all`

Opens the main Software page:

![](https://github.com/munki/munki/wiki/images/managed_software_center.png)

`munki://developer-google`

Opens Managed Software Center to a page listing all the items with developer "Google":

![](https://github.com/munki/munki/wiki/images/developer_google.png)

`munki://myitems`

Opens Managed Software Center to the My Items view.

`munki://updates`

Opens the application to the Updates view:

![](https://github.com/munki/munki/wiki/images/updates_view.png)

`munki://detail-Firefox`

Displays the detail page for Firefox.

The link format is `munki://detail-[item name]`, where 'name' is the pkginfo 'name' key (and not the 'display_name').
Detail links are case sensitive.

![](https://github.com/munki/munki/wiki/images/screen_shots_in_descriptions.png)


#### Caveats

Like any URL, some characters may need to be URL-encoded. For example, replace spaces in links with `%20`. 

Except for `detail` links, links aren't case sensitive. They will however bring up a page with the same case as in the link. Thus, linking to munki://developer-graham%20gilbert rather than munki://developer-Graham%20Gilbert will work but be visually inconsistent with what Managed Software Center will show if just browsing to items developed by Graham Gilbert (with capital Gs).

(This wiki doesn't allow these munki:// protocol links to be clickable. Copy them and paste them into your browser's URL field or use the `open` command from your shell, ie. `open munki://detail-Firefox`)