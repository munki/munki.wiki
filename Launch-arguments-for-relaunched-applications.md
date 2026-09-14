> [!NOTE]
>
> This page describes a Munki 7.4 feature. Munki 7.4 is currently in development. Test this configuration with a Munki 7.4 development or beta client before deploying it broadly.

**This new feature requires a build of Munki 7.4.0.5858 or later.**

Managed Software Center can assist a user in quitting applications that block a pending update. After a successful update, it can also reopen applications it closed when the user leaves **Reopen applications after update** selected.

By default, an application is reopened without additional arguments. Some applications have launch arguments that control how they restore state. The `blocking_applications_with_launch_args` pkginfo key supplies arguments for individual applications when Managed Software Center reopens them.

This feature requires Assisted Quit. See [Assisted Quit of Blocking Applications](Assisted-Quit-of-Blocking-Applications) for the ManagedInstalls preferences and other Assisted Quit options.

## Configure launch arguments

Add `blocking_applications_with_launch_args` to the pkginfo item being updated. Its value is a dictionary:

- Each dictionary key identifies a blocking application.
- Each dictionary value is an array of strings to pass to that application when it is reopened.
- An empty array makes the application a blocking application without adding any launch arguments.

For example, this item treats Google Chrome as a blocking application. If Assisted Quit closes and later reopens Chrome, it passes `--restore-last-session` to Chrome:

```xml
<key>blocking_applications_with_launch_args</key>
<dict>
    <key>Google Chrome.app</key>
    <array>
        <string>--restore-last-session</string>
    </array>
</dict>
```

Each array element is one application argument. Munki passes the array directly to the application. It does not run a shell, split arguments on spaces, or interpret shell quoting.

Do not include `/usr/bin/open`, `--args`, or shell quoting in this array. Those are part of a command-line invocation of `open`, not arguments for the application itself.

For example, pass two separate application arguments as two strings:

```xml
<key>blocking_applications_with_launch_args</key>
<dict>
    <key>Example.app</key>
    <array>
        <string>--profile-directory</string>
        <string>Profile 2</string>
    </array>
</dict>
```

## Combine with `blocking_applications`

`blocking_applications_with_launch_args` adds its dictionary keys to the item's blocking applications. You do not need to repeat a configured application in `blocking_applications`.

Use `blocking_applications` for applications that should block the item but do not need arguments. Munki combines the strings in `blocking_applications` with the keys in `blocking_applications_with_launch_args`.

```xml
<key>blocking_applications</key>
<array>
    <string>Firefox.app</string>
</array>
<key>blocking_applications_with_launch_args</key>
<dict>
    <key>Google Chrome.app</key>
    <array>
        <string>--restore-last-session</string>
    </array>
</dict>
```

In this example, Firefox and Google Chrome both block the update. Chrome receives `--restore-last-session` if it is reopened. Firefox is reopened without additional arguments.

You may instead list Firefox in `blocking_applications_with_launch_args` with an empty array. This is somewhat cleaner in that all blocking applications are defined in one dictionary:

```xml
<key>blocking_applications_with_launch_args</key>
<dict>
    <key>Firefox.app</key>
    <array>
    </array>
    <key>Google Chrome.app</key>
    <array>
        <string>--restore-last-session</string>
    </array>
</dict>
```

Firefox and Google Chrome both block the update. Firefox is reopened without additional arguments, while Chrome receives `--restore-last-session`.

`blocking_applications` remains an array of strings. Do not replace it with a dictionary.

If the same application appears in both keys, Munki treats it as one blocking application and uses the arguments from `blocking_applications_with_launch_args`.

## Identify applications

Dictionary keys accept the same application identifier forms as `blocking_applications`:

- Application bundle name, with or without the `.app` extension, such as `Google Chrome` or `Google Chrome.app`.
- Full process executable path, such as `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`.

Munki resolves equivalent identifiers to the running application bundle. For example, `Google Chrome` in `blocking_applications` and `Google Chrome.app` in `blocking_applications_with_launch_args` refer to the same application.

Use application bundles as blocking applications. A launch argument for a non-application process does not cause that process to be reopened. See [Blocking Applications](Blocking-Applications) for details on how Munki matches blocking application identifiers.

## Interaction with inferred blockers

When neither `blocking_applications` nor `blocking_applications_with_launch_args` is present, Munki retains its existing behavior of inferring blocking applications from application entries in the item's `installs` array.

When either key is present, Munki uses only the configured blockers. This includes an explicitly empty array or dictionary. An empty dictionary can therefore suppress blocker inference from `installs`:

```xml
<key>blocking_applications_with_launch_args</key>
<dict>
</dict>
```

Likewise, an empty `blocking_applications` array results in no blocking applications.

```xml
<key>blocking_applications</key>
<array>
</array>
```

## When arguments are used

Configured arguments affect only the application's relaunch configuration. Managed Software Center uses them only when all of the following are true:

- `MSCOfferToQuitBlockingApps` is enabled.
- The application is running and Managed Software Center closed it through Assisted Quit.
- The user selected **Reopen applications after update**.
- The update completed successfully.
- The application is not being removed.

Existing Assisted Quit safeguards are unchanged. Launch arguments do not cause an application to be closed or reopened when it otherwise would not be.

## Example test

After updating the pkginfo and running `makecatalogs`:

1. Enable `MSCOfferToQuitBlockingApps` on a test client.
2. Make the item available in Managed Software Center and open the configured application.
3. Start an update, choose **Quit Apps and Update**, and leave **Reopen applications after update** selected.
4. Confirm that the application reopens after the update succeeds.
5. Confirm that the application behaved as expected for its configured arguments.

For Google Chrome and `--restore-last-session`, open several tabs before the update and confirm they are restored when Chrome reopens. You can also confirm the argument on the main Chrome process:

```sh
ps -ww -axo command= | grep '[G]oogle Chrome.app/Contents/MacOS/Google Chrome' | grep -- '--restore-last-session'
```

Application support for launch arguments varies. Consult the application's documentation before deploying an argument to users.
