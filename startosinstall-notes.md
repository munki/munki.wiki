### What is this?

These are development notes for work on adding "native" support for using `startosinstall` to install macOS upgrades.

### Code location

Code is in the Munki3_macosinstall branch, and is currently limited to a single new module, munkilib/osinstaller.py

### How to test

I recommend using a VM for early testing and using snapshots to quickly roll back to pre-testing state.

Use git to checkout the Munki3_macosinstall branch. Use `sudo -s` to operate as root, and `cd` to the `munki/code/client` directory in the cloned Git repo.

#### 10.12.4 upgrade success

Here is a successful test of starting an upgrade from 10.11.6 to 10.12.4. This was run in an active user session:

```
# python
>>> from munkilib import osinstaller
>>> osinstaller.startosinstall("/Volumes/VMware Shared Folders/Shared/macOS_10.12.4.dmg")
    Mounting disk image /Volumes/VMware Shared Folders/Shared/macOS_10.12.4.dmg
Starting macOS 10.12.4 install...
    Preparing to run macOS Installer...
	0..20..40..60..80..    Got SIGUSR1 from startosinstall
    Signaling PID: 617 that we are ready to reboot.
    Waiting to reboot for 300 seconds...
    Process signaled okay for reboot...
    System going down for install...
True
```

#### 10.12.3 upgrade success

Here is a successful test of starting an upgrade from 10.11.6 to 10.12.3. This was run via ssh while the target VM was at the loginwindow (IOW, no-one was logged in):

```
>>> from munkilib import osinstaller
>>> osinstaller.startosinstall("/Volumes/VMware Shared Folders/Shared/Install macOS 10.12.3_16D32.dmg")
    Mounting disk image /Volumes/VMware Shared Folders/Shared/Install macOS 10.12.3_16D32.dmg
Starting macOS 10.12.3 install...
    Preparing to run macOS Installer...
	0..20..40..60..80..    Got SIGUSR1 from startosinstall
    Signaling PID: 827 that we are ready to reboot.
    Waiting to reboot for 300 seconds...
    Process signaled okay for reboot...
    System going down for install...
True
>>>
```