### Introduction

Starting with version 7.1, Munki supports two preferences to control retries of failed downloads. This is designed to make the Munki client retry in the face of a (hopefully) temporary loss of network connectivity. This can commonly occur when a Mac is waking from sleep, switching from one Wifi access point to another, or switching from Wifi to wired Ethernet (or vice-versa).

Download retries are not enabled by default. Admins must at least set the value of the `DownloadRetries` preference to a value between 1 and 10 to enable the feature.

#### New ManagedInstalls preferences:

These preferences allow the admin to opt-in to `managedsoftwareupdate` download retries (and tune the behavior)

| Key | Type | Default | Description |
| --- | -------- | ------- | ----------- |
| DownloadRetries | Integer | 0 | Number of times to retry a failed download. Valid values are 0-10. |
| DownloadRetrySleepSeconds | Integer | 10 | How many seconds to wait between retries. Valid values are 1-30. |

#### Known issue

If a download is retried, it does not resume a partial (failed) download; it starts again from the beginning.
