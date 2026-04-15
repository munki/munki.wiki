# Deploying GarageBand, Logic Pro, MainStage
Deploying GarageBand, Logic Pro X/Logic Pro, and/or MainStage will require different avenues of deployment depending on the versions of the apps.

In January 2026 Apple released new versions of Logic Pro and MainStage and the method that the essential/optional content is deployed.
Prior to January 2026, these apps used standard package installer files, with the new "modernised" apps, they are distributed as `.aar` (Apple Archive) files.

## Deployment options
GarageBand and the "legacy" versions of Logic Pro X and MainStage can still be deployed by re-packaging them (after removing the Mac App Store receipt file) and importing them into Munki, however the new Logic Pro and MainStage apps now seem to require a valid app store purchase either through VPP + MDM distribution, or via the Mac App Store directly.

### Deploying content packs
There are a few methods of deploying the content packs:

#### Method 1
Using [loopdown](https://github.com/carlashley/loopdown) to download and deploy the content as either a post-install script (either in the package itself or defined in the pkginfo).

For the "modernised" Logic Pro and/or MainStage, other methods such as a Launch Daemon configured to watch specific file paths may be needed to trigger a run.

This method supports both the "legacy" type deployment and the "modernised" type deployment.

Note: The Python version is deprecated and will be replaced with a Swift implementation by the middle of May 2026.

More details about the `loopdown` utility are [documented in it's wiki](https://github.com/carlashley/loopdown/wiki).

#### Method 2

> ***
This method installs the "CoreContents" packages in order to avoid the GarageBand first run download. As of January 23rd, 2017 and GarageBand 10.1.5 this method still works but could become deprecated at anytime.
***


##### Import Apple Loops

1. Download the two CoreContents packages:
    * [GarageBandCoreContent2.pkg](http://audiocontentdownload.apple.com/lp10_ms3_content_2015/MAContent10_GarageBandCoreContent2.pkg)
    * [GarageBandCoreContent_v3.pkg](http://audiocontentdownload.apple.com/lp10_ms3_content_2013/MAContent10_GarageBandCoreContent_v3.pkg)

1. Now you will want to use munkiimport on the two packages.

    Requirements (for silent install):
    ```txt
    MAContent10_GarageBandCoreContent_v3.pkg
    MAContent10_GarageBandCoreContent2.pkg
    ```


1. The above CoreContent packages contain the same package identifier as such munki will, by default, only attempt to install the latest version (V3) however GarageBand 10.1.0 requires both. You will need to modify your pkginfo for the `MAContent10_GarageBandCoreContent_v3.pkg` package to require `MAContent10_GarageBandCoreContent2.pkg`. Sample snippets below:


    MAContent10_GarageBandCoreContent-2.0.0.0.1.1256150330.plist
    ```xml
    	<key>update_for</key>
    	<array>
    		<string>GarageBand</string>
    	</array>
    	<key>version</key>
    	<string>2.0.0.0.1.1256150330</string>
    ```

    MAContent10_GarageBandCoreContent-3.0.0.0.1.1256150330.plist
    ```xml
    	<key>requires</key>
    	<array>
    		<string>MAContent10_GarageBandCoreContent-2.0.0.0.1.1256150330</string>
    	</array>
    	<key>update_for</key>
    	<array>
    		<string>GarageBand</string>
    	</array>
    	<key>version</key>
    	<string>3.0.0.0.1.1256150330</string>
    ```

1. Optional Apple Loops packages can be set placed in your manifests `optional_installs` array or set as an `update_for` if you wish for them to be deployed as well.


Resource: [Download all of the GarageBand content loops](http://www.amsys.co.uk/2015/02/download-garageband-logic-pro-x-content-loops-deployment/)
