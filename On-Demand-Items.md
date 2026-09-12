Munki supports on-demand user installation/execution of certain 'self-service' items. When an item marked as supporting "OnDemand" install is included in the list of optional_installs, an end-user can install/execute this item whenever they wish, and as often as they'd like -- in other words, installing/running such an item does not cause the item to be classified as "installed". This can be useful to allow users to run scripts that perform maintenance tasks that normally require elevated privileges, or other guided workflows.

If the "OnDemand" key is present and set to True:
1. The item is never considered installed
    1. This means Munki will never think it needs to be removed (because it's not installed)
    1. This also means that Munki will not run an `installcheck_script`.
1. If you add such an item to a regular manifest:
    * In `managed_installs`: Munki will try to install the item over and over and over (since it is never considered installed)
    * In `managed_updates`: It will never be updated (since it is never considered installed)
    * In `managed_uninstalls`: It will never be removed (since it is never considered installed)
    * In `optional_installs`: **This is the only functional choice.**
1. If chosen by the user for optional install, the item will be installed and then removed from the local SelfServeManifest--thus making it available for a future re-install

A coming feature in Munki may be the ability to customize the text label on the button so that you can more clearly indicate to the user that the 'action' behind the button is something will 'run' instead of install. Without that ability to customize the text it defaults to any other optional install text label for the button as it goes through it's states of 'installing' (all-caps) once pressed and resetting to 'install' since, as mentioned above, it is never 'cleared' by being considered installed. Localization would be achievable as well, see [Customizing Text Button Labels for On Demand or Optional Installs](Customizing-Text-Button-Labels-for-On-Demand-or-Optional-Installs).

To illustrate one possible workflow around adding an OnDemand item, please see the use case documented by Shea Craig:
https://sheagcraig.github.io/configuring-and-reconfiguring-the-default-mail-reader-self-service-through-munki-and-a-tale-of-woe/