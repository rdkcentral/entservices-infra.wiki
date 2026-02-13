# Overview


## IPreinstallManager Interface
This interface is used to generate JSON-RPC code. This API is used by the SceneSet to check for apps to preinstall on bootup.

## Notification Methods

| Method Name | Arguments | Notifies | Description |
|----------|----------|----------|----------|
| onAppInstallationStatus | None | array - object (as a string) <br> - packageId - string <br> - version - string <br> - state - enum <br> -- installed <br> -- installFailure <br> - failReason - enum (optional) <br> -- signatureVerificationFailure <br> -- persistenceFailure | Emitted when the installation of a preinstalled app succeeds or fails |
| onComplete | None | None | Emitted when the installation of all preinstalled apps completes.  This is a response when startPreinstall is complete. |


## Interface Methods
| Method Name | In Parameters | Out Parameters | Description |
|----------|----------|----------|----------|
| startPreinstall | forceInstall - bool forces an install of an app in the preinstall pacakge directory | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | This API will check the preinstall directory to find the list of packages to be preinstalled.  If forceInstall is true then the Preinstall Manager will always install the app.  If forceInstall is false then the Preinstall Manager will get the list of installed packages from the Package Manager and determine if the package is already installed.  If the package is already installed then it will not install the package unless if the preinstalled package is a newer version.  If the package is not installed then the Preinstall Manager will always install the app |