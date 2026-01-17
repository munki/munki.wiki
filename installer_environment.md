This pkginfo key allows the admin to specify arbitrary environment variables for use by `/usr/sbin/installer`.

Some (broken) packages and pre/post script that only do the right thing if `/usr/bin/installer`'s environment is that of the current console user. Since Munki runs as root, this is not the case when Munki installs items.

You may be able to work around broken pre/postinstall scripts that reference the current username or user home by specifying the correct values in an **installer_environment** dictionary.

Here's the most common implementation:

```xml
    <key>installer_environment</key> 
    <dict> 
        <key>USER</key> 
        <string>CURRENT_CONSOLE_USER</string> 
    </dict>
```

Which causes Munki to substitute the current console user name (or root if there is none). Alternately, you could specify a known-to-exist local user:

```xml
    <key>installer_environment</key> 
    <dict> 
        <key>USER</key> 
        <string>localstudentuser</string> 
    </dict>
```