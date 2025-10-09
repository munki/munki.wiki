Munki 7 has a few logging changes to note.

### Timestamp format

Logs in `/Library/Managed Installs/Logs` are now written with each line having an [RFC 3339](https://datatracker.ietf.org/doc/html/rfc3339) date format like `2024-07-01T17:30:32-08:00`:
```
2025-10-09 09:25:34.175-07:00 Finishing...
2025-10-09 09:25:34.181-07:00 Saving application inventory...
2025-10-09 09:25:34.187-07:00     Performing postflight tasks...
2025-10-09 09:25:34.780-07:00 ### Ending managedsoftwareupdate run ###
```

In earlier versions of Munki, the timestamp was formatted differently:
```
Oct 09 2025 09:26:09 -0700 Finishing...
Oct 09 2025 09:26:09 -0700 Saving application inventory...
Oct 09 2025 09:26:09 -0700     Performing postflight tasks...
Oct 09 2025 09:26:10 -0700 ### Ending managedsoftwareupdate run ###
```

### LogToSyslog

When the ManagedInstalls preference `LogToSyslog` is true, in addition to writing logs in `/Library/Managed Installs/Logs`, Munki 7 will also log to Apple unified logging.

> Earlier versions of Munki used the Python `logging` module, and more specifically the `logging.handlers.SysLogHandler` handler to log to syslog. A long time ago, that resulted in log entries being added to `/var/log/system.log`. But frankly, I have no idea where those log entries ended up in recent versions of macOS.

You can retreive the logging for `managedsoftwareupdate` with
```
sudo log show --predicate 'subsystem==[c]"com.googlecode.munki.managedsoftwareupdate"'
```
(Note the `[c]` to trigger case-insensitive matching; there is a bug in Munki 7.0 that causes the `subsystem` to sometimes be `com.googlecode.munki.managedsoftwareupdate` and sometimes `com.googlecode.munki.ManagedSoftwareUpdate`; this will be addressed in Munki 7.0.1, where it will consistently be `com.googlecode.munki.managedsoftwareupdate`.)

Other Munki logs can be extracted from the unified logging using alternate subsystem names; for example you can get the appusaged logging like so:
```
sudo log show --predicate 'subsystem=="com.googlecode.munki.appusaged"'
```
The general format for the subsystem is "com.googlecode.munki.\<logname>" where \<logname> is the name of the log (minus the filename extension) in `/Library/Managed Installs/Logs`.
