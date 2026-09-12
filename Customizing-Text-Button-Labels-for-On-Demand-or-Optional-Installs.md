Up until Munki 7.4 (unreleased/tentative at time of this wiki page creation), you could not customize the text on the buttons for On Demand, Optional Installs, or the new and 'dynamic' or automatically generated Optional Uninstall capability. Historically the introduction of On Demand even pre-dated localization altogether - while this would feel limiting if you wanted to mimic the interface for Apple's App Store for the Mac using the verb "Get" on its labels, it was even more incongruous for an On Demand task that explicitly never reaches an 'installed' state.

Further, when you click the 'install' button for an On Demand item, by default the button read 'installing' while in progress and showed status text in the Update view to that effect, which could be a poor experience for the user.

To both enable the customization for Optional Installs and counteract this less-reassuring feedback during interaction with an On Demand item, custom_action_labels have been introduced. As a (contrived, convoluted) theoretical, perhaps you want an Optional Install nopkg item to allow users to request access to a software title or service or system, (we'll wave our hands about wiring up removals/updates and auth in general 😅). A pkginfo that would like to customize the button to a stanza in this format, at the 'root', depth-wise in the pkginfo, in the form of an opening dict and sub-keys as strings:

```xml
      <key>custom_action_labels</key>
      <dict>
          <key>install</key>
          <string>Request</string>
          <key>installing</key>
          <string>Requesting…</string>
          <key>installed</key>
          <string>Requested</string>
          <key>remove</key>
          <string>Cancel</string>
          <key>removing</key>
          <string>Cancelling</string>
          <key>update</key>
          <string>Confirm</string>
      </dict>
```

Note that capital-casing is used even though the button labels become upper-cased, as they appear in status text alongside progress indicators on the Update view.

On Demand items only need (and only use) the `install` and `installing` key values.

For Optional Installs you should also put consideration into if you want an item to be removable, which makes customizing `installed` somewhat superfluous as the logic path would not be reached.

Localization will respect the fallback_locale and the same dict/key/string stanza can be customized per language you wish to support as per [Pkginfo Localized Strings](Pkginfo-Localized-Strings)