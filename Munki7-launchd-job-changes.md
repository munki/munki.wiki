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

Possible options might include replacing the launchd job with one of your own, or implementing a Munki preflight script that sleeps a random time.

#### Replacement LaunchDaemon

(Details to be added in the near future)

#### Preflight script

Munki pre- and postflight scripts are documented [here](Preflight-And-Postflight-Scripts).  
You might implement a preflight script that slept a random number of seconds before continuing. In order for the random sleep to happen only when the automatic background run is triggered, you may want to check the value of the first argument given to the script (in sh/bash/zsh that would be stored in `$1`) -- when the automatic background job is triggered, that argument is "auto".