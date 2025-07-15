As a part of RDK-E, Application Infrastructure is being re-architected for AI 2.0.  In this new version, Application Infrastructure is migrating into multiple Thunder plugins.  One of the new AI 2.0 components is the Lifecycle Manager.  This page describes the overview of the Lifecycle Manager component, its design, its APIs, and a high level design of the Lifecycle Manager Thunder plugin.



## Overview
The Lifecycle Manager is responsible for maintaining the platform state of all loaded applications.  It is a Thunder plugin that exposes a Thunder interface for its API.  The components that interact with the Lifecycle Manager are the App Manager, Firebolt gateway, and other legacy gateways.  





## Rules and Policy
The Lifecycle Manager does not contain business logic or decision-making policies.  Instead, the Lifecycle Manager has clearly defined policies that it enforces.  Below is a list of enforced policies:



If an app crashes then the Lifecycle Manager will alert App Manager 
If a visible app crashes then App Manager will alert main UI app to take action
If a system app crashes then App Manager will restart it
The Lifecycle Manager detects a crash but does not take any action other than notifying the App Manager
There will be no business logic in the Lifecycle Manager.  All business logic will be in the App Manager or the main UI app



| App Info | Visible to External | Details |
|----------|----------|----------|
| appInstanceID | Yes |          |
| appId | Yes |          |
| currentLifecycleState | Yes |          |
| timeOfLastLifecycleStateChange | No | monotonic time |
| activeSessionId | Yes |          |
| targetLifecycleState| Yes | running, active, suspended, hibernated, unloaded |
| mostRecentIntent | Yes | Most recent intent sent to the app.  Lifecycle manager holds on to the last received intent |
| runtimeStats | Yes | Stats about a container.  This can be returned if desired verbose level is set in getLoadedApps|



## Responsibilities
The Lifecycle Manager has the following responsibilities:

The Lifecycle Manager knows the lifecycle state of each app
The Lifecycle Manager is a state machine that hooks into other components
The Lifecycle Manager is informed by the App Manager about which state an app should go into
The Lifecycle Manager is responsible for moving an app from its current state into the new state (i.e. changing states)
The Lifecycle Manager will know how to transition an app from one state to another
The Lifecycle Manager will only support platform lifecycle states.  Ripple and AS will receive state changed notifications, and they will be responsible for converting platform lifecycle states into Firebolt lifecycle states (version 0, version 1, or version 2)


## Thunder Plugin Classes and Interfaces
Below are the list of classes and interfaces found in the Lifecycle Manager Thunder plugin.



### ILifecycleManager Interface
This interface is used to generate COM-RPC code.  A JSON-RPC implementation will not be provided. <todo, check how to do this inside the C++ header file>.  This API is used by the App Manager. <todo: create a separate interface to be used by Ripple.  multiple interfaces on the same plugin>

#### Notification Methods 

| Method Name | Arguments | Returns | Description |
|----------|----------|----------|----------|
| onAppStateChanged | appId - string <br><br> state - enum <br><br> appInstanceId - uint_128 (UUID) <br><br> errorReason - enum (optional), state timeout, app abort, etc. | None | Emitted when the state of a running apps has changed, including if it's terminated either gracefully or via a crash.  All states will be reported to the App Manager (but not all states will be sent to the app..  Loading and Hibernating)|


#### Interface Methods (called by App Manager)

| Method Name | In Parameters| Out Parameters | Description |
|----------|----------|----------|----------|
| getLoadedApps | verbose - unit (verbose level) | apps - an array of strings.  See table above <br><br> returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | Gets a list of apps that are currently loaded and in one of the lifecycle states (including hibernated apps).  The strings will hold JSON formatted objects.  The contents of this object is defined in the table above.  The JSON object will also include the app's current state. <br><br> Verbose level can include stats from the Runtime Manager about the container|
| isAppLoaded | appId - string | loaded - bool <br><br> returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | Returns true if app is loaded.  False otherwise |
| spawnApp | appId - string <br><br> appPath - string <br><br> appConfig - string - config.xml <br><br> runtimeAppId - string (optional) <br><br> runtimePath - string (optional) <br><br> runtimeConfig - string (optional) - config.xml <br><br> launchIntent - string (optional) <br><br> targetLifecycleState - enum (ACTIVE, PAUSED, SUSPENDED, HIBERNATED) <br><br> launchArgs - string <br><br> launchConfig - Runtime Config Object | errorReason - string <br><br> appInstanceId - string (UUID) <br><br> returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | Launches an app.  This will be an asynchronous call. <br><br> Lifecycle manager will create the appInstanceId once the app is loaded.  Ripple is responsible for creating a token.  <br><br> The intent will be a Firebolt intent for Firebolt apps.  The intent is a pure passthrough to Ripple, etc <br><br> For non-Firebolt apps, LCM will convert launchArgs to meaningful environment variables when launching a container <br><br> The LCM will populate the userId and groupId values, and they will be extracted from the appPath. <br><br> The userId and groupId will be used when creating a display with the Window Manager.  These values will also be passed to the Runtime Manager. <br><br> enableDebugger will be part of the launchConfig object <br><br> environmentVars will be part of the launchConfig <br><br> The launchConfig will contain the appType (INTERACTIVE_APP or SYSTEM_APP) |
| setTargetAppState | appInstanceId - string (UUID) <br><br> targetLifecycleState - enum (ACTIVE, PAUSED, SUSPENDED, HIBERNATED) <br><br> launchIntent - string (optional) |  returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | Moves a currently loaded app between states |
| unloadApp | appInstanceId - string (UUID) | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error <br><br> errorReason - string| Begins a graceful shutdown of the app.  Moves the app through the lifecycle states till it ultimately ends in app container being terminated. <br><br> This is an asynchronous call, clients should use the onAppStateChange event to determine when the app is actually terminated. <br><br> This moves an app to the unloaded state |
| killApp | appInstanceId - string (UUID) | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error |          |
| sendIntentToActiveApp | appInstanceId - string (UUID) <br><br> intent - string | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error <br><br> errorReason - string | Sends arguments to a launched app.  This API is used for sending deeplinks to an application.  This can only be sent to an active app.  This method does nothing if the app is not active, and an errorReason is returned. |


### ILifecycleManagerState Interface
Notifications that the Firebolt gateway listens to on Lifecycle Manager
#### Notifications

| Method Name | Arguments | Returns | Description |
|----------|----------|----------|----------|
| onAppLifecycleStateChanged | appId - string <br><br> appInstanceId - uint_128 (UUID) <br><br> oldLifecycleState - enum <br><br> newLifecycleState - enum <br><br> navigationIntent - string (optional.  is present when newLifecycleState is activate_requested)| None | Notifies the new state and the Firebolt gateway will do what it needs to do.  This is a traditional notification |

### ILifecycleManagerState Interface
Interface Methods for the Firebolt gateway to call on Lifecycle Manager



| Method Name | In Parameters | Returns | Description |
|----------|----------|----------|----------|
| appReady | appId - string | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | Called in app is ready |
| closeApp | appId - string <br><br> closeReason - enum (UserExit, Error, KillAndRun, KillAndActivate) | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | A call to the Lifecycle Manager to request an app is killed.  KillAndRun and KillAndActivate are for Netflix use cases (this allows for an app to be run again)|



