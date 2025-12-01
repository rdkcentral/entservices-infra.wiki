# Overview
The Storage Manager is responsible for maintaining the space on the flash disk needed for Web Applications to store Browser functions such as Cookies and Local Storage.  It is a Thunder plugin that exposes a single Thunder interface(s) called IStorageManager.  The components that interact with the Storage Manager are Runtime Manager, Package Manager and IUI. 

# Rules and Policy


Allocate a directory for an app so that it is available when the app is first loaded.
Destroys the directory when the app is uninstalled.
Destroys and recreates the directory on demand.


# Responsibilities
In this below section the term "Plugin" would explicitly refer to the Storage Manager Thunder Plugin.

The Storage Manager has the following responsibilities:

Plugin must serve an interface for the Package Manager, Runtime Manager and EntOS Store, facilitating the launch and allocation of Storage Space in Flash disk for apps.
Plugin should name the folders with the appId parameter for quick resolution
Plugin should assign correct permissions for a given folder based on the userId and Groupd Id
Plugin should not delete the folder for any clear operations and only do so when the application is uninstalled
Plugin should exempt some folders based on the request parameter when clearAll method is invoked.

# Sequencing

<img width="678" height="631" alt="image" src="https://github.com/user-attachments/assets/9e065ffd-16a2-44cd-aa85-88ce77aeba81" />


# API Definition
## IStorageManager
### Methods


| Method Name | In Parameters | Returns | Description |
|----------|----------|----------|----------|
| getStorage | appId  - string <br><br> userId - integer <br><br> groupId -integer | path  - string (path to a directory or image file) <br><br> size - uint (overall size in KB) <br><br> used - uint (used space in KB) <br><br> returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | Returns the storage location for a given app id <br><br> Called by Runtime Manager|
| createStorage | appId  - string <br><br> size - uint (in KB) | path  - string (path to a directory or image file) <br><br> error  - string <br><br> returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | Returns a storage path or an error <br><br> Called by the Package Manager after installing an app <br><br> Realignment based on Dynamic User ID Allocation |
| deleteStorage | appId  - string | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error <br> error  - string | Deletes storage for a given app id <br><br> Called by the Package Manager after uninstalling an app |
| clear | appId  - string | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error <br><br> error  - string| Clears storage for a given app id. <br><br> Called by the Home UI.  This also clears device storage as well |
| clearAll | exemptionAppIds(optional) - array of strings | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error <br><br> error  - string | Clears all app data except for the exempt app ids.  <br><br> Called by IUI.  This also clears device storage as well <br><br> if exemptionAppIds param is not present delete all app storage|
