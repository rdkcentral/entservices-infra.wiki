# Overview
The Package Manager is responsible for maintaining the installation/uninstallation along with providing metadata for installed applications.  It is a Thunder plugin that exposes multiple Thunder interface(s) for its API.  The components that interact with the Package Manager are System/Home apps and App Manager. 

# Rules and Policy
In this below section the term "Plugin" would explicitly refer to the Package Manager Thunder Plugin.

## Installation / Uninstallation
Plugin does not contain business logic or decision-making policies regarding App Installation or Uninstallation.  Instead, the EntOS Store would drive the installation/uninstallation process and App Manager provides the direction of when an App can be safely installed when it is currently in use. 

Plugin should reuse the [libpackage.so](http://libpackage.so/) same as Runtime Manager, which will verify the signature of the Package before installation and decompression.

Plugin should replace the package unless its locked.

Should an app installation fail, the Plugin will notify the subscriber (EntOS Store) along with the failure reason. App Installation can fail for many reasons

signatureVerificationFailure - package didn't have the same signature expected.
packageMismatchFailure - EntOs package and version didnt match the version provided by package.
invalidMetadataFailure - Metadata(Config.xml) inside the package was not valid.
persistenceFailure - There were problems in persisting the new app due to storage space or disk error.
Plugin should update the configuration in disk during install to allow faster indexing and launching of the apps.

Plugin should enable support in future for updating System apps such as IUI.

Plugin should always check lock count controlled by App Manager to make decision on packages if they are currently mounted.

Plugin should be able to ingest additional metadata and place it in (/opt/persistent/secure) during installation step.

## Application Locking
Plugin will allow App Manager to lock an application before its launch and will be released by App Manager when the App cache is no longer necessary.

Plugin will verify the signature of the widget and will unpack the contents of the widget to a path in the device. This path will be shared back to App Manager, which will eventually provide this information to Runtime Manager.

Plugin will provide gateway permission path information back to the App Manager so Ripple or any other gateway can retrieve it from the Path.

Plugin should update any pending apps which is marked with a package lifecycle state of InstallBlocked

There could 2 types of CDL data for the staging area

In Progress downloads - This should be cleaned up by the CDL process on boot.
Install Blocked Apps - This could be both system app and other apps which was not terminated in the previous session.


## State Management
Plugin should manage a Caching mechanism to empower fast launching of apps. Widget packages are always signature verified before decompression, maintaining a cache enables a faster turnaround during launch process.

After Boot, the Plugin should update the status of the [Apps Thunder Subsystem ](https://rdkcentral.github.io/Thunder/plugin/subsystems/)once the cache is ready. EntOs and App Manager can listen to the status of Thunder Subsystem.

Plugin can store the state of the package configuration during boot in secure persistence(/opt/persistent/secure). Plugin can set a flag for devices which are migrating from AI, this could help in faster bootstrap on the consecutive reboot.

Plugin should warm the cache during boot, install and lock phase of the launch process.

Plugin should create a cache of installed apps including pre-installed apps, expectation here is to just use config values from the Package and create the below table.

Plugin should manage a Runtime State of the below information

| State Info | Visible to External | Updated On | Details |
|----------|----------|----------|----------|
| packageId | Yes | Boot, Install|          |
| preInstalled | No | Boot |          |
| version | Yes| Boot, Install|          |
| lockCount |No | Lock | Reference count to denote how many instances of launches were done for the same app. e.g. Cobalt will be used by YouTube and YouTube Kids, Plugin cannot update the cobalt package until all the Apps are unloaded. |
| packageLifecycleState | No | Boot, Download, Install | Enum - <br> Installing, <br> Installed, <br> InstallBlocked, <br> Uninstalling, <br> UnInstalled |
| configObject | Yes | Boot, Install | Serialized Name/Value pairs of the Config information |
| gatewayMetadataPath | Yes | Lock | Acquired during lock, will be used by LifecycleManager (passed via App Manager) to share the path for Gateway. |
| unpackedPath | Yes | Lock| Acquired during lock, will be used by Runtime Manager (passed via App Manager) to mount the contents to container. |


# Responsibilities
The Package Manager has the following responsibilities:

The Package Manager must serve an interface for the EntOS Store, facilitating the installation and uninstallation of apps.
The Package Manager must authenticate the signature of a Package prior to its install and read operations using the libpackage library. 
The Package Manager must recognize the difference between pre-installed and user-installed packages.
The Package Manager must serve a package data interface for various components, including App Manager, with details such as the roster of installed apps, file system consumption, and additional metadata.
The Package Manager must maintain a Cache to empower faster installation and launching of the apps.

# Thunder Plugin Classes and Interfaces
Below are the list of classes and interfaces found in the Package Manager Thunder plugin.

## IPackageInstaller Interface
This interface is used to generate JSON-RPC code. This API is used by the system apps / Home app to schedule installs and uninstalls.

### Notification Methods

| Method Name | Arguments | Notifies | Description |
|----------|----------|----------|----------|
| onAppInstallationStatus | None | array - object (as a string) <br> - packageId - string <br> - version - string <br> - state - enum <br> -- installed <br> -- uninstalled <br> -- installFailure <br> -- uninstallFailure <br> - failReason - enum (optional) <br> -- signatureVerificationFailure <br> -- persistenceFailure | Emitted when the Installation status of a queued requested has changed, including if it's terminated either gracefully or via a crash. |


### Interface Methods
| Method Name | In Parameters | Out Parameters | Description |
|----------|----------|----------|----------|
| install | packageId - string <br><br> version - string <br><br> additionalMetadata <br> -Name/Value pairs <br><br> fileLocator - string | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error <br><br>failReason - enum (optional) <br> -signatureVerificationFailure <br> -packageMismatchFailure <br> -invalidMetadataFailure <br> -persistenceFailure | additionalMetadata can be customized per partner like Rogers vs Comcast which can be used alongside the package manifest.  PreloadPriority can be different per partner.|
| uninstall | packageId - string  | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error <br><br> errorReason-string| Locked app can be uninstalled but it has to wait till the app is unloaded. When the lock count becomes zero, state will be verified for UninstallBlocked and then cleaned up. <br><br>App is not installed is an error. |
| listPackages | None | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error <br><br> packages - [ { <br><br> packageId - string <br><br> version - string <br><br> packageState - PackageLifecycleState Enum <br><br> digest - string  <br><br> sizeKb - long <br><br> } ] | |
| config | packageId - String <br><br> version - String| returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error <br><br> configObject - Runtime Config Object | |
| packageState | packageId - String <br><br> version - string | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error <br><br> state - enum ( <br><br> Installing <br><br> InstallationBlocked <br><br> Installed <br><br> UnInstalling <br><br> UnInstalled <br><br> ) | If no package is installed it should throw an error. |


## IPackageHandler Interface
This interface is used to generate both Com-RPC code. This interface will be used by App Manager.

### Interface Methods

| Method Name | In Parameters | Out Parameters | Description |
|----------|----------|----------|----------|
| lock | packageId - String <br><br> version - String <br><br> lockReason - enum (System App, Launch) | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error <br><br> lockId - monotonic integer <br><br> unpackedPath - string <br><br> configMetadata - Runtime Config Object <br><br> appMetadata -  <br><br> Map<name,value> | appContextPath - Any context specific to the Application can be found here. This would be used for sharing Firebolt permission path for the Firebolt gateway. |
| unlock | packageId - String <br><br> version - String| returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | Only Locked apps can be unlocked|
| getLockedInfo | packageId - String <br><br> version - String| returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error <br><br> unpackedPath - string <br><br> configMetadata - Runtime Config Object <br><br> appMetadataPath - string <br><br> gatewayMetadataPath - string <br><br> locked - bool | Use Reference count to verify and populate the locked state. |