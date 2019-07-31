A point of pain for some Munki admins is that the munkitools package requires a restart. Any package that requires a restart can be more difficult to install, as it is more disruptive and often requires end-user cooperation.

#### Why a restart?
The need for a restart was originally driven by the need for several LaunchDaemons and LaunchAgents for Munki to be able to do its job. On a restart, all previously existing LaunchDameons and LaunchAgents are stopped and unloaded, and all currently existing LaunchDameons and LaunchAgents are loaded and started. This is a clean and robust way to ensure the correct versions of the correct jobs are running, and works across all supported versions of macOS without the need for scripting.

#### Avoiding a restart(?)
It is possible via package scripting (preinstall and postinstall scripts) to unload and load LaunchDaemons, and with very careful scripting, also unload and load user-level LaunchAgents, but there are some challenges here.

* First: various versions of Munki contain different sets of LaunchDaemons and LaunchAgents. A script that wants to ensure the correct LaunchDaemons and LaunchAgents are running after install needs to know Munki's entire history of LaunchDaemons and LaunchAgents to ensure any of these items that might have been installed in the past are stopped and unloaded before install of the current version.  
* Second, and more significant: Since these LaunchDaemons and LaunchAgents control Munki itself, a package script that stops or removes out-of-date LaunchDaemons and LaunchAgents will kill the Munki session attempting to install the updated Munki tools. This means that Munki cannot update its own LaunchDaemons without requiring a restart.

#### Updating Munkitools
Fortunately the Munki LaunchDaemons do not change often, and so it is usually possible to update the Munki tools by installing all the subpackages _except_ for the launchd package, avoiding the need for a restart.

This led to the common strategy used by Munki admins to upgrade Munki on their fleet: decompose the Munki distribution (meta)package into its component packages and import _those_ into Munki. Since only the munkitools_launchd component package requires a restart, and since Munki can determine whether or not it needs to be installed, a Munki tools update that does not include an updated launchd component package can be installed without needing a restart. See [[Updating Munki Tools]] for more information.

#### Deploying Munki
Traditional deployment workflows that utilized NetBoot or booting from an alternate volume, like using NetRestore, NetInstall, DeployStudio or Imagr, or even newer alternatives like Bootstrappr and Installr are not negatively impacted by the need to reboot, since the packages are being installed to volume other than the current boot volume as part of the initial setup process (Installr does have issues with the High Sierra Installer not honoring RestartRequired key in packages). When the machine eventually boots into the newly configured OS volume, the Munki components are already in place and the launchd jobs load and run without need for yet another restart.

#### Deployment changes
But many organizations have moved or are moving to deployment workflows utilizing DEP and MDM. In these workflows, the Munki tools may be installed during or shortly after the Setup Assistant that appears on first boot of a new machine. These workflows don't really have a UI/UX for installed packages that need a reboot for full functionality. So you either have a partially-broken Munki install until the machine is eventually rebooted, or some script/tool created by the admin has to do the reboot. Neither is an appealing prospect.

#### DEP-triggered workflow
Erik Gomez created an alternate Munki package building script called `make_munki_mpkg_DEP.sh` for this workflow. It contains scripts to load the Munki LaunchDaemons. Once the GUI user logs in, the appropriate LaunchAgents are loaded as well. This is a better UX for DEP-triggered Munki enrollments. That script is in the Munki code repo here: https://github.com/munki/munki/blob/master/code/tools/make_munki_mpkg_DEP.sh  
Use of the script is similar to that of the `make_munki_mpkg.sh` script described here: [[Building Munki packages]]

#### Future developments
It would seem that it would be ideal to have _one_ munkitools package that was flexible/smart enough to be used in all the common deployment scenarios. Alas, I think that would be very difficult to do right. The key issue is that any pre/postinstall scripts in the launchd package would have to _not_ run if the package was being installed by Munki (so that the scripts did not kill the Munki run). The package would then revert to requiring a restart. One might imagine a future version of Munki that set some flag (environment variable or flag file) that the package scripts could detect, but then you have the issue of old Munki clients installing this package and killing themselves. If you have ideas on solving these issues, the Munki team would love to hear them!