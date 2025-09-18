# Overview
The RDK-E platform provides a feature to play video playback in container mode using [rialto ](https://rdkcentral.github.io/rialto/)session. When this feature is enabled apps running in container mode can play video using rialto session.
 Based on apps state changes, rialto session  will be inactive/active .

When user launch the app, RunAppManager runs the app. Before  RunAppManager starts container, we start a rialto session with RIALTO_SOCKET_PATH & AppId with window id.
RIALTO_SOCKET_PATH can be set from the app's config parameter. 

When app exits, rialto server session gets deactivated.

# Rules and Policy
There are no APIs or interfaces on this feature.
This feature  works when DISTRO_FEATURE rialto_in_dac is enabled.
