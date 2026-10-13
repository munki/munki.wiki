> [!NOTE]
> This page describes a new feature planned for Munki 7.4, currently in development.

Munki can defer installer downloads when macOS reports that the Mac is using a low-data connection. Administrators can set a per-item size threshold, make exceptions for particular items, and choose whether users may override a deferred download in Managed Software Center.

## What Munki considers a low-data connection

Munki uses the network state reported by macOS. A connection is considered low data when macOS marks it as [expensive](https://developer.apple.com/documentation/network/nwpath/isexpensive) or [constrained](https://developer.apple.com/documentation/network/nwpath/isconstrained). This includes cellular and personal-hotspot connections, and networks using Low Data Mode (currently only authoritatively documented for [iOS/iPadOS](https://support.apple.com/102433)).

Munki does not measure connection speed, signal strength, or a data allowance. A slow connection is not necessarily a low-data connection.

The connection state is checked once during each `managedsoftwareupdate` run. A change during the run is used on the next run.

## Configuring download deferral

Set the `MaxSizeOverLowDataConnection` preference to enable download deferral:

- `-1`, the default, disables low-data download deferral.
- `0` defers auto/default downloads with a positive installer size.
- A positive value defers auto/default downloads whose `installer_item_size` exceeds that value. The unit is KB.

The threshold applies to each item individually. It is not a total data budget: several items below the threshold may still download during the same run.

Use the `download_on_low_data` pkginfo key to set an exception for an item:

- `always` downloads the item regardless of the threshold.
- `never` defers the item regardless of its size.
- `auto`, or an omitted key, uses the configured size threshold.

For example, an organization could set the threshold to `0`, then set `download_on_low_data` to `always` for a small set of important applications.

## Managed Software Center

A deferred item is shown as **Download paused — low data connection**.

When `AllowLowDataOverride` is enabled, Managed Software Center shows a **Download anyway** button for the deferred item. After confirmation, it starts an update check and downloads the item.

The override is one-time. Munki removes it when it begins the download, so it cannot automatically approve a later version of the item.

## Exceptions and limits

Items whose `force_install_after_date` has been reached download even on a low-data connection. Their required dependencies are also allowed to download.

An installer already in Munki’s download cache is not deferred, because installing it transfers no additional data.

Munki skips background precaching while on a low-data connection. This applies regardless of the size threshold or per-item exception settings.

This feature governs installer downloads only. It does not prevent all Munki network activity.

## Screenshots

<img width="800" alt="Low data deferred download image" src="https://github.com/user-attachments/assets/2e470d90-5c26-42c5-96e3-9d2e67291a1e" />
<img width="800" alt="Low data more info image" src="https://github.com/user-attachments/assets/d3d641cf-68e2-4501-bcf1-61c4a31ffba5" />


