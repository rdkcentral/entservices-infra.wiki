# Overview
The Runtime Manager loads apps into containers.  It is responsible for creating containers, installing API gateway specific tokens into a container, opening ports in a container, loading runtimes and apps, and placing an application in hibernation.

## IRuntimeManager Interface
### Notification Methods


| Method Name | Arguments | Description |
|----------|----------|----------|
| onStarted | appInstanceId - uint_128 (UUID) | Triggered when a container is started |
| onTerminated | appInstanceId - uint_128 (UUID) | Triggered when a container is shutdown |
| onFailure | appInstanceId - uint_128 (UUID) <br><br> error - string | This notification is sent if there is failure |
| onStateChanged | appInstanceId - uint_128 (UUID) <br><br> state - enum| Possible state values: <br><br> Starting, running, suspended, hibernating, hibernated, waking, terminating, terminated |

### Interface Methods
Called by Lifecycle Manager


| Method Name | In Parameters | Returns | Description |
|----------|----------|----------|----------|
| run | appId - string <br><br> appInstanceId - string (UUID) <br><br> appPath- string <br><br> runtimePath- string (optional) <br><br> launchConfig - Runtime configuration object <br><br> ports - array of integers (optional).  socket ports to allow <br><br> paths - array of strings (optional) <br><br> debugSettings - array of strings (optional) | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error| This API will create a container, install API gateway specific tokens into a container, open ports in a container, and loads the needed runtime and app inside of a container.  The package manifest will contain the size needed for the container.  The app path will contain the package manifest for the app.  <br><br> This method will create a container and start the container. <br><br> The runtime's package manifest has the entry point for the init process to run (located inside the runtimePath).  The entry point is under the "source" attribute of the package manifest. <br><br> The tokens from the Firebolt Gateway will be passed as part of the environmentVars.  <br><br> Sockets will contain a list of extra ports for the container to allow.  The Firebolt gateway port(s) will be passed along here.  <br><br> Paths contains an additional set of files and directories to map into the container.  Examples include the unix domain socket for Wayland and Rialto sockets.  <br><br>userId and groupId are determined by LCM (we will revisit if this should come from the Storage Manager).  The LCM needs this info when creating a display with Window Manager.  <br><br> debugSettings can include additional ports to open for gdb and other settings for debugging.  This should not be enabled for production builds. <br><br> The runtime manager should store both the appPath and the runtimePath to allow for reconfiguration of the container during its lifetime.  <br><br> This is an asynchronous method.  Some basic checks are made (such as the paths are valid) before returning success.  <br><br> The environment variables will be passed along as part of the runtime configuration object.  <br><br> The userId and groupId values will be extracted from the appPath.  The userId and groupId will be used when making storage calls to the Storage Manager. <br><br>The run method will talk with the Window Manager to create a Wayland display to use for the container. |
| hibernate | appInstanceId - uint_128 (UUID) | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | Hibernates a container, app, or runtime.  Asynchronous|
| wake | appInstanceId - uint_128 (UUID) <br><br> state - enum (running or suspended) | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | Wakes up a container from hibernate.  Asynchronous |
| suspend |appInstanceId - uint_128 (UUID) | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | Suspends a container, app, or runtime.  This could do nothing, but we can use this to restrict network or memory.  Synchronous|
| resume | appInstanceId - uint_128 (UUID) | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | Resumes a suspended container.  Synchronous|
| terminate | appInstanceId - uint_128 (UUID) | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | Terminates a container, app, or runtime with a SIGTERM |
| kill | appInstanceId - uint_128 (UUID) | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | Kills a container a container, app, or runtime with SIGKILL |
| getInfo | appInstanceId - uint_128 (UUID) <br><br> info - string (JSON object) | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | This should contain information like RAM, CPU usage, GPU memory, and other stats |
| annotate | appInstanceId - uint_128 (UUID) | key - string <br><br> value - string | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | Annotates are sent to Dobby for recording.  This is used for metrics. |

