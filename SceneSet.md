# Overview
The RDK-E platform provides a sceneset plugin for the RDK community. The sceneset is responsible for launching the RDK Reference App, monitoring for RDK Reference App crashes and restarting the Reference App if needed. It uses the App Manager to launch the RDK Reference App and it will listen to App Manager onAppLifecycleStateChanged events to determine if the Reference App needs to be restarted.

## Rules and Policy
* There are no APIs or interfaces on this plugin
* Plugin will start (via a systemd service) once all the AI 2.0 managers are running

## Callsign
org.rdk.SceneSet
