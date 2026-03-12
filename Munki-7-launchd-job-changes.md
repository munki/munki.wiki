### Introduction

Munki 7 changes several of the launchd jobs. Admins may need to deal with the implications of one specific change.

### Details

Munki 7 removes the "supervisor" binary, which was used in previous versions of Munki in the launchd jobs that called `managedsoftwareupdate`. It provided two functions: one was to monitor the `managedsoftwareupdate` process and kill it if it ran "too long". The other function, used in the "com.googlecode.munki.managedsoftwareupdate-check" LaunchDaemon, was to sleep a random amount of time before running `managedsoftwareupdate`. The launchd job was defined to run hourly at 10 minutes after the hour, use `supervisor` to sleep a random time (up to one hour), and then run `managedsoftwareupdate`.

The reason for the random sleep was to prevent all Munki clients from attempting to contact the server simultaneously: the random sleep "spreads out the load" over the hour.

In Munki 7, since all the command-line tools are now compiled binaries, and because of the complexity around "Responsible Process" with PPPC/TCC (Apple's privacy protections that can interfere with `managedsoftwareupdate`'s ability to do its job), it was decided to simplify the chain of running processes by eliminating the `supervisor` binary, and just having the launchd jobs call `managedsoftwareupdate` directly.

For the `supervisor` function that kills a `managedsoftwareupdate` session that has run "too long", `managedsoftwareupdate` itself  now has replacement functionality: when it is run, and it sees another `managedsoftwareupdate` process that has been running "too long", it kills that other process before continuing its own execution.

Instead of a random sleep, the "com.googlecode.munki.managedsoftwareupdate-check" LaunchDaemon in Munki 7 is now defined to run once every 3600 seconds (3600 seconds = 1 hour). Since most machines will start up, shutdown, sleep, and wake at different times, run times for most machines should still be "spread out" and not happen all at once.

But if you manage a bunch of machines that are configured to start up at the same time (say, a large number of "lab" machines), you may find a large number of them all contacting the Munki server at the same time, placing excessive load on  the server. You may need to find methods to "spread out" the `managedsoftwareupdate` runtimes for these machines.

### Options

> [!NOTE]
> None of these workarounds/solutions are officially supported by the Munki developers. Consider discussing these with other Munki admins in the munki-discuss Google Group, or in the #munki channel in MacAdmins Slack.

Possible options might include a script that delays the first run after start up, implementing a Munki preflight script that sleeps a random time, or replacing the launchd job with one of your own.

#### Startup delay script

You might implement a script like the following:
```bash
#!/bin/bash

# Useful (maybe) for sites/orgs that have a lot of Macs start up at the same
# time to prevent them all from running the periodic check at the same time
#
# Have this script run at boot.
#
# Unloads Munki's periodic background check job;
# sleeps a random time up to an hour;
# reloads Munki's periodic background check job

SLEEPTIME=$(( RANDOM % 3600 ))

/bin/launchctl bootout system/com.googlecode.munki.managedsoftwareupdate-check
/bin/sleep $SLEEPTIME
/bin/launchctl bootstrap system/ /Library/LaunchDaemons/com.googlecode.munki.managedsoftwareupdate-check.plist
```

If you use Outset, you could put this script in `/usr/local/outset/boot-every/`; otherwise, you'll need a mechanism to run it at each boot.

#### Munki preflight script

Munki pre- and postflight scripts are documented [here](Preflight-And-Postflight-Scripts).  
You might implement a preflight script that slept a random number of seconds before continuing. In order for the random sleep to happen only when the automatic background run is triggered, you may want to check the value of the first argument given to the script (in sh/bash/zsh that would be stored in `$1`) -- when the automatic background job is triggered, that argument is "auto".

A downside of this approach is that while an "auto" run is sleeping, no other runs can happen, even manual runs.

#### Replacement LaunchDaemon
  
**Warning:** This example only works if Munki 7 is already installed.  Running it with Munki 6 will damage the “com.googlecode.munki.managedsoftwareupdate-check” LaunchDaemon. This prevents Munki clients from automatically checking for updates. To avoid this, add Munki 7 as a required item.  
  
One way to replace the "com.googlecode.munki.managedsoftwareupdate-check" LaunchDaemon is to create a “nopkg” item with an “install_check” and “postinstall” script.  
You can replace the default key `StartInterval` for a `StartCalendarInterval` key with a random number.   
The install_check script will check if the default key is used and if true it will run the “postinstall script”.  
  
When you update new Munki 7 updates in the second Munki run it will replace the default key `StartInterval` for a `StartCalendarInterval` key with a random number again.  
  
installcheck_script:  
```
#!/bin/zsh --no-rcs

#########################
### General arguments ###
#########################

LaunchDaemonPath="/Library/LaunchDaemons/com.googlecode.munki.managedsoftwareupdate-check.plist"
MunkiVersion=$(/usr/local/munki/managedsoftwareupdate -V | cut -d . -f1)

###################
### Main script ###
###################

# Validate if version of Munki is 7 otherwise it will damage managedsoftwareupdate-check.plist LaunchDaemon and Munki 6 or lower won't run automagically anymore
if [[ $MunkiVersion -lt 7 ]]; then
    echo $MunkiVersion
    echo "Munki 6 or lower is installed, can't change managedsoftwareupdate-check.plist LaunchD item"
    exit 1
fi

# Validate if a random minute is set in custom LaunchDaemon
if [[ -f "${LaunchDaemonPath}" ]]; then
	Minute="$(plutil -extract StartCalendarInterval.0.Minute raw "/Library/LaunchDaemons/com.googlecode.munki.managedsoftwareupdate-check.plist")"
fi

if [[ -z "${Minute}" ]]; then
	/bin/echo "A random minute to run Munki is currently not set."
	exit 0
fi

/bin/echo "The random minute to run Munki is currently set to "${Minute}"."

# Validate if the current random minute is valid
if ! (( "${Minute}" >= 5 && "${Minute}" <= 59 )); then
	/bin/echo "Will be reset, as this is not between 5 and 59."
	exit 0
fi

exit 1
```
  
postinstall_script:  
```
#!/bin/zsh --no-rcs

#########################
### General arguments ###
#########################

LaunchDaemonLabel="com.googlecode.munki.managedsoftwareupdate-check"
LaunchDaemonPath="/Library/LaunchDaemons/com.googlecode.munki.managedsoftwareupdate-check.plist"

###################
### Main script ###
###################

echo "Edit Munki 7 auto launchd item for clients to run at random start times using managedsoftwareupdate --auto"
# Create custom LaunchDaemon
RandomMinute="$(/usr/bin/jot -r 1 5 59)"


/usr/libexec/PlistBuddy -c "Delete :StartInterval" "$LaunchDaemonPath" 2>/dev/null
/usr/libexec/PlistBuddy -c "Add :StartCalendarInterval array" "$LaunchDaemonPath"
/usr/libexec/PlistBuddy -c "Add :StartCalendarInterval:0 dict" "$LaunchDaemonPath"
/usr/libexec/PlistBuddy -c "Add :StartCalendarInterval:0:Minute integer $RandomMinute" "$LaunchDaemonPath"


# this postinstall should run installhelper in the background, with it then waiting until
# managedsoftwareupdate isn't running and then (re)load Munki's launchd items as needed

/usr/local/munki/libexec/installhelper launchd

```
