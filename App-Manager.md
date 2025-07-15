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
| | | |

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