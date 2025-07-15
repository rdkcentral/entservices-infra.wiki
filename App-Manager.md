# App Manager 
As a part of RDK-E, Application Infrastructure is being re-architected for AI 2.0.  In this new version, Application Infrastructure is migrating into multiple Thunder plugins.  One of the new AI 2.0 components is the Application Manager.  This page describes the overview of the Application Manager component, its design, its APIs, and a high level design of the Application Manager Thunder plugin.



## Overview
The Application Manager provides the Resident App APIs for running and managing apps.  It is a Thunder plugin that exposes a Thunder interface for its API.  The components that the Application Manager interacts with are the Resident App, Package Manager, Lifecycle Manager, Storage Manager, and the Window Manager. 

There will only be one app running per appId.

## getInstalledApps Return Result

| App Info | Visible to External | Details |
|----------|----------|----------|
| appId    | Yes     | The ID of an app     |
| lastActiveIndex    | Yes     | 1 being the oldest app that was active, and App Manager will increment an app's lastActiveIndex whenever the app becomes active again.  There can be gaps in the index numbers. E.g. 1, 4, 5, 6, 10, 11, 15     |
| lastActiveTime | Yes | Used by App Manager and EPG.  This value stores the last time in UTC when it left or entered the ACTIVE state.  If UTC time is not known then this value is not updated.  The app manager persists this value. This is an optional value.  If an app has never been launched or if the last used time is not known then this value is not included. This value applies to both INTERACTIVE and SYSTEM apps. App Manager uses lastActiveTime for preloading, etc |
| type | Yes | The type of an app. Possible values INTERACTIVE_APP, SYSTEM_APP, HOME_APP. <br><br> INTERACTIVE_APPs are launchable. <br><br> HOME_APPs are also INTERACTIVE_APPS. <br><br> INTERACTIVE_APPs and SYSTEM_APPs are installable |
| versionString | Yes | The version string of the app. This is a free form non-empty string |

## getLoadedApps Return Result:
This is pretty much the information coming from the Lifecycle Manager.

| App Info | Visible to External | Details |
|----------|----------|----------|
| type | Yes | The type of an app. Possible values INTERACTIVE_APP, SYSTEM_APP <br><br> INTERACTIVE_APPs are launchable  <br><br> HOME_APPs are also INTERACTIVE_APPS <br><br> INTERACTIVE_APPs and SYSTEM_APPs are installable |
| targetLifecycleState | Yes | The target lifecycle state of an app |
| lifecycleState | Yes | The current lifecycle state of a loaded app.  This is optional.  Valid values also include transitional states |
| appInstanceId | Yes | An id representing the instance of a loaded application (but not running) |
| appId | Yes | The ID of an app |
| activeSessionId | Yes | A session id representing the instance of this application when active.  This is only present when active (ACTIVE, ACTIVATE_REQUESTED, and DEACTIVATE_REQUESTED).  This is optionally returned. |

### Notification Methods
| Method Name | Arguments | Description |
|----------|----------|----------|
| onAppInstalled | appId - string <br><br> appInstanceId - uint_128 (UUID)| Triggered when an app is terminated |
| onAppUninstalled | appId - string | Triggered when a launchable app has been uninstalled. Apps may be uninstalled while running, uninstalling an app doesn't force it to close.|
| onAppLifecycleStateChanged | appId - string <br><br> appInstanceId - uint_128 (UUID)  <br><br> newState - enum <br><br> oldState  - enum <br><br> errorReason - enum | Triggered whenever there is a change in the lifecycle state of a running app. <br><br> If there is an error then the newState will be unloaded and the error enum is populated with the corresponding error|
| onAppLaunchRequest | appId - string <br><br> intent - string (JSON object) <br><br> source - string | Triggered when an app launch request is received from an external component. For example DIAL launch request, or app to app launch requested from a running Firebolt app.|
| onAppUnloaded | appId - string <br><br>version - string | Triggered when a new launchable app is installed for the first time or a different version is installed.|


## IAppManager Interface

| Method Name | In Parameters | Out Parameters | Description |
|----------|----------|----------|----------|
|getInstalledApps |None | apps - an array of string objects (JSON) where each object corresponds to a launchable app.  See table above <br><br> returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | Returns a list of apps available to be launched along with some select meta data about the app <br><br> Including apps that aren't currently installed but available to be installed. <br><br> This list is retrieved from the Package Manager on startup and cached.  The cache will be updated as installed packages change.         |
| isInstalled | appId - string | installed - bool <br><br> returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | Returns true if appId is installed and false if not |
| getLoadedApps | None | apps - an array of string objects (JSON).  See table above <br><br> returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | Returns a list of currently loaded apps (i.e. there is a container), their lifecycle state and various meta-data about the app |
| launchApp | appId - string <br><br> intent - string (optional) <br><br> launchArgs - string (optional) | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | Launches an app with optional launch arguments or firebolt intent. <br><br> By default, the app is not focused on launch.  The UI app can also talk to the window manager directly to set an apps focus. <br><br> This will activate an app - ACTIVE state <br><br> This is called when we want to display an app.  This API is for INTERACTIVE_APPs <br><br> The appInstanceId is returned in the onAppLifecycleStateChanged event <br><br> Success means that App Manager receives the request and it makes sense (it is an app that it knows about).  It does not mean that the request is complete.  The request will send an onAppLifecycleStateChanged event when complete. <br><br> launchArgs will be passed for apps that do not support intent.  This is a not defined format of arguments <br><br> intent - Firebolt defined intent <br><br> Either intent (for Firebolt apps) or launchArgs will be used, but not both <br><br> Launch app will always succeed (if the request makes sense) because the App Manager will make space |
| preloadApp | appId - string <br><br> launchArgs - string (optional) | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error <br><br> error - string | This API is for INTERACTIVE_APPs <br><br> This puts the app into one of the loaded lifecycle states that are not active <br><br> This will put an app in a container, but the app will not be ACTIVE <br><br> Success means that App Manager receives the request and it makes sense (it is an app that it knows about).  It does not mean that the request is complete.  The request will send an onAppLifecycleStateChanged event when complete.  Success also means that the app manager will attempt to preload.  Success does not mean that the app will be preloaded <br><br> launchArgs will be passed for apps that do not support intent.  This is a not defined format of arguments. <br><br> This can fail if there is not enough RAM or space to preload the app. <br><br> The app will be in the PAUSED state (hidden) if an app is preloaded. If an app is not able to be preloaded then an onAppStateChanged event will not be sent. |
| closeApp | appId - string | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | Moves an app from ACTIVE state to RUNNING state (state change done by Lifecycle Manager) <br><br> This API is for INTERACTIVE_APPs <br><br> If the state is not ACTIVE then this call does nothing. <br><br> The app manager will decide on the final state (depending on rules) |
| terminateApp | appId - string | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | Starts terminating a running app.  <br><br> This will trigger a clean shutdown |
| startSystemApp | appId - string | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | This API is for SYSTEM_APPs. <br><br> This will start a system app and put it in the PAUSED state.|
| stopSystemApp | appId - string | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | This API is for SYSTEM_APPs. <br><br> This will gracefully shutdown a system app.|
| activateSystemApp | appId - string | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | This API is for SYSTEM_APPs.  This will move the state of the system app to ACTIVE |
| deactivateSystemApp | appId - string | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | This API is for SYSTEM_APPs.  This will move the state of the system app to PAUSED |
| hibernateSystemApp | appId - string | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | This API is for SYSTEM_APPs.  This will move the state of the system app to HIBERNATED. |
| killApp | appId - string | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | This will force a close (or kill) of an app.  This will kill either INTERACTIVE or SYSTEM apps |
| sendIntent |appId - string <br><br> intent - string (the message to pass to the app).  JSON object | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | Sends an intent to a loaded app, a message will typically be a firebolt intent / deeplink <br><br> The use case today is that sendIntent is used for ACTIVE apps, but intents can be sent to apps that are in non-ACTIVE state too |
| clearAppData | appId - string | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | Clears all persistent data for a single app.  This includes local storage and secured storage app |
| clearAllAppData | None | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | Clears all persistent data for all apps |
| getAppMetadata | appId - string <br><br> metaData - string (the name of the meta-data) |result - string <br><br> returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error| Retrieves meta data about an installed app |
| getAppProperty | appId - string <br><br> key - string (the name of the property to get) |result - string <br><br> returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error |Gets a property for a given app <br><br> Examples: pinlock, inactivePriority|
| setAppProperty |appId - string <br><br> key - string (the name of the property to get) <br><br> value - the property value to set, this can be a boolean, number, string or object type | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error |Sets a property for a given app <br><br> These properties need to be persisted <br><br> This can be used to set an app's priority. This can be used to set hibernation delay|


## App Manager Policies
Each app will have a priority.  For example: Netflix and YouTube will be priority 1 and all other interactive apps will be priority 2.  The top priority of level 2 will be determined based on last used time.

If a priority level 1 app needs to be unloaded then last used time will be used to determine which level 1 app to unload.  The oldest used apps will be hibernated.

The actual last used time is not used to determine policy.  Instead, an ordered list of apps based on when they were last active is used.

If we need to terminate a hibernated app then we simply kill it.



### Priority levels:

0 - A system app that cannot be stopped.  If a level 0 app terminates then the system will be broken.  Interactive apps will never be a level 0.

1 - Will always be preloaded and won't be kicked out in preference to keeping a priority 2 app preloaded.  Level 1 apps will always be first picked to be preloaded.

2 - Are all equal and fill in the available RAM.  The last used time will be used to determine the higher priority apps of level 2.


### State Decision Policies
Preload Policy - based on priority level and last used time

Hibernation Policy - based on last used and is irrespective of priority level.  The only exception is priority level 0 apps which are never hibernated.  If the App Manager is told to hibernate a system app (using the hibernateSystemApp API) then it will.

Terminate Policy - based on priority level and last used time.  E.g. Level 2 apps that were the least recently used (last active time) are terminated first.  If there are no level 2 apps and we need RAM then level 1 apps can be terminated based on least recently used.  

Hibernation Termination Policy - A wake is not required to terminate a hibernated app

Suspend Delay Policy - there should be a defined delay to move an app to suspend state assuming there is enough resources.  The suspend delay period will not be honored if resources are needed.  If an active app is moved into the running state then it will not be moved into the suspended state until after the delay period



Priority is for preloading and keep loaded.

Time is used for moving apps to hibernated state.



| Property Name | Type | Description |
|----------|----------|----------|
| maxRunningApps | integer | Provides access to the the maximum number of apps to maintain in the running or suspended state.|
| maxHibernatedApps | integer | Provides access to the the maximum number of apps to maintain in the hibernated state. |
| maxHibernatedFlashUsage | integer | Provides access to the the max size of flash to use for hibernated apps. The value is in mebibytes. |
| maxInactiveRamUsage | integer | Provides access to the the max amount of ram available for inactive apps. The value is in mebibytes. |

