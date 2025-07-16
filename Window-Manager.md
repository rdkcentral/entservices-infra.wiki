# Overview
The RDK-E platform provides a window manager for the RDK community and EntOS.  The window manager is responsible for creating Wayland displays, application composition, managing windows, and input / focus handling. 

The window manager is an open-source component and is available for the RDK community.



## Wayland
The window manager will support application composition and graphical manipulation of Wayland clients.  Wayland is a communication protocol that defines the communication between clients (applications) and a compositor (display server).  All graphical applications will run as Wayland clients on the RDK.  These include native applications, web & Lightning applications (where the browser is a Wayland client), Luna applications, Android applications, and others.  Third party applications will only use Wayland client APIs (libwayland-client & libwayland-egl) and Essos APIs (Essos and westeros-sink), but they will not have access to any of the Westeros / Wayland window manager extensions.



## Westeros
Westeros is a light-weight Wayland compositor and is the Wayland compositor available on the RDK. It uses the Wayland protocols, and it is designed to be compatible with applications built to use Wayland compositors. It implements a library that enables an application to create one or more Wayland displays. It supports the creation of normal, nested, and embedded Wayland compositors. A normal compositor displays its composited output to the screen, while a nested compositor sends its composited output to another compositor as a client surface. An embedded compositor allows the application that has created the embedded Wayland compositor to incorporate its composited output into the applications UI.



## Thunder Plugin
The window manager will run inside a Thunder plugin, and it can be activated using the Thunder/WPEFramework APIs.  The window manager itself will be compiled into a shared library.  The window manager Thunder plugin will load the window manager’s shared library file after the plugin has been activated.  After the window manager shared library is loaded then the Thunder plugin will call the needed window manager APIs to start the native window manager.  On startup, there will be a systemd service that will be responsible for activating the window manager Thunder plugin after the Thunder framework is available.

 

The window manager will expose its APIs using the Wayland protocol (using Westeros extensions) and Thunder RPC.  Both means should call the exact same native window manager C/C++ API.  For example, the window manager will expose a public C/C++ API called setProperties.  The Thunder plugin will expose a Thunder RPC API called setProperties and there will be a Westeros Wayland extension called set_properties.  If the Thunder RPC setProperties method is called by an application then the Thunder plugin should call the window manager’s C/C++ setProperties API exposed by the window manager’s share library file.  In a similar fashion, if the window manager’s Wayland extension API is called then the window manager should call its C/C++ setProperties API method.  This will ensure that the same path for handling window manager calls is used for both the Wayland and Thunder RPC IPC paths.  Please refer to the diagrams below for more detail.



Window Manager Communication
<img width="980" height="453" alt="image" src="https://github.com/user-attachments/assets/bcc7c242-2e5b-43f0-8a62-7bfb7f3cc211" />



 

Window Manager IPC to Native APIs
<img width="916" height="655" alt="image" src="https://github.com/user-attachments/assets/03f47548-ddc5-4102-9379-aa46ad03e4d3" />


# Interfaces


## Wayland Interfaces
Below are the Firebolt shell, surface, and window manager APIs available using Wayland & Westeros Extensions. 

## Interface: firebolt_shell

### Enums

```
<enum name="firebolt_surface_type">
    <description summary=" surface types"> 
        Describes the surface type and passed to the get_firebolt_surface
    </description>
    <entry name="standard" value="1" summary="a regular surface"/>
    <entry name="video" value="2" summary="a video surface"/>
    <entry name="popup" value="3" summary="Display on top of all other surfaces.  Does not have input focus."/>
    <entry name="notification" value="4" summary="Display on top of all other surfaces.  Receives input focus."/>
</enum>
```

### Requests

```
<request name="get_firebolt_surface">
    <description summary="create a firebolt shell surface from a surface">
        Create a firebolt_surface wrapper around wl_surfaces
    </description> 
    <arg name="id" type="int" />     
    <arg name="surface" type="uint"/>
    <arg name="type" type="uint" enum="firebolt_surface_type"/>
</request>
```

### Events
```
<event name="firebolt_video_surface_id">
   <description summary="sent in reply to a get_firebolt_surface request for video surfaces">
        Returns a video id string if a video surface is requested from the get_firebolt_surface request
   </description>
    <arg name="id" type="int" summary="id of surface"/> 
   <arg name="video_id" type="string" summary="the video id for identifying the hardware video surface"/>
</event>
```

```
<event name="firebolt_video_surface_id">
   <description summary="sent in reply to a get_firebolt_surface request for video surfaces">
        Returns a video id string if a video surface is requested from the get_firebolt_surface request
   </description>
    <arg name="id" type="int" summary="id of surface"/> 
   <arg name="video_id" type="string" summary="the video id for identifying the hardware video surface"/>
</event>
```

```
<event name="on_focus">
   <description summary="sent when a display is focused">
   </description>
</event>
```

```
<event name="on_blur">
   <description summary="sent when a display is blurred">
   </description>
</event>
```


## Interface: firebolt_surface

### Enums

```
<enum name="firebolt_surface_visibility">
    <description summary="surface visibility">
       Passed as the visibility argument for the set_visible request.
    </description>
    <entry name="hide" value="0" summary="hide the surface"/>
    <entry name="show" value="1" summary="show the surface"/>
</enum>
```

### Requests

```
<request name="destroy" type="destructor">
    <description summary="destroy the firebolt_surface">
        Destroy the firebolt_surface object. This removes the
        association with the underlying wl_surface or hardware video
        surface and removes the surface from the composition.
    </description>
</request>
```

```
<request name="set_name">
    <description summary="set the name of the firebolt_surface">
        Sets the name of the surface
    </description>
    <arg name="name" type="string"/>
</request>
```

```
<request name="set_visible">
    <description summary="set the visibility of the surface">
        Setting to 0 makes the surface not visible.
    </description>
    <arg name="visible" type="uint" enum="firebolt_surface_visibility"/>
</request>
```

```
<request name="set_bounds">
    <description summary="set the surface bounds">
        The surface bounds of a surface is its composited pixel
        position and dimensions.  If unset then the surface is set
        to the top left, with width and height that match the underlying
        surface dimensions.
 
        The width and height of the effective surface bounds must be
        greater than zero. Setting an invalid size will raise an
        invalid_size error.
    </description>
    <arg name="x" type="int"/>
    <arg name="y" type="int"/>
    <arg name="width" type="int"/>
    <arg name="height" type="int"/>
</request>
```

```
<request name="set_crop">
    <description summary="set the cropping of the surface within the surface">
        Sets the cropping of a given surface.
 
        Cropping works on an arbitrary scale, not on pixels. The input
        surface is defined as a rectangle with width and height of 1.0
        and therefore all cropping values should be fixed point
        values between 0.0 and 1.0 inclusive.
 
        For example to crop the top right quarter of the video
        then set (x, y, width, height) to (0.5, 0.0, 0.5, 0.5).
    </description>
    <arg name="sx" type="fixed"/>
    <arg name="sy" type="fixed"/>
    <arg name="swidth" type="fixed"/>
    <arg name="sheight" type="fixed"/>
</request>
```

```
<request name="set_zorder">
    <description summary="set the relative z-order of the surface">
        Sets the z-order of the surface relative to other surfaces within
        the client’s display.
 
    </description>
    <arg name="zorder" type="fixed"/>
</request>
```

```
<request name="set_opacity">
    <description summary="set surface opacity">
        Sets the opacity of the surface.  It may not be possible to set the opacity on hardware video surfaces.
 
        The opacity should be in the range of 0.0 - 1.0 inclusive.
    </description>
    <arg name="opacity" type="fixed"/>
</request>
```

### Events
None


## Interface: firebolt_wm

### Enums
None

### Requests

```
<request name="set_properties">
   <arg name="id" type="string" summary="id of the app or group"/>
   <arg name="x" type="int" summary="the left position of the surface in pixel screen coordinates"/>
   <arg name="y" type="int" summary="the top position of the surface in pixel screen coordinates"/>
   <arg name="width" type="uint" summary="the width of the graphics surface in pixel screen coordinates"/>
   <arg name="height" type="uint" summary="the height of the graphics surface in pixel screen coordinates"/>     
   <arg name="render_width" type="uint" summary="the width of the graphics rendering"/>
   <arg name="render_height" type="uint" summary="the height of the graphics surface in pixel screen coordinates"/>            
   <arg name="opacity" type="fixed" summary="opacity factor"/>
   <arg name="zorder" type="int" summary="location in the z-order"/>
   <arg name="visible" type="int" summary="the visibility of the surface"/>
   <arg name="crop_x" type="fixed" summary="the cropping left insert (before scale?)"/>
   <arg name="crop_y" type="fixed" summary="the cropping top insert (before scale?)"/>
   <arg name="crop_width" type="fixed" summary="the cropping width (before scale?)"/>
   <arg name="crop_height" type="fixed" summary="the cropping height (before scale?)"/>
</request>
```

```
<request name="create">
    <description summary="set surface opacity">
        Defaults:
        x, y = 0
        Width, height, display width, display height = device resolution
        Opacity = 1.0
      Visible = false
      Z-order = topmost + 1
      Crop_x, crop_y = 0
      Crop_width, crop_height = 1.0
    </description>
 
   <arg name="id" type="string" summary="id of the app or group"/>
</request>
```

```
<request name="create_with_bounds">
   <arg name="id" type="string" summary="id of the app or group"/>
   <arg name="x" type="int" summary="the left position of the surface in pixel screen coordinates"/>
   <arg name="y" type="int" summary="the top position of the surface in pixel screen coordinates"/>
   <arg name="width" type="uint" summary="the width of the graphics surface in pixel screen coordinates"/>
   <arg name="height" type="uint" summary="the height of the graphics surface in pixel screen coordinates"/>                
</request>
```

```
<request name="create_with_properties">
   <arg name="id" type="string" summary="id of the app or group"/>
   <arg name="x" type="int" summary="the left position of the surface in pixel screen coordinates"/>
   <arg name="y" type="int" summary="the top position of the surface in pixel screen coordinates"/>
   <arg name="width" type="uint" summary="the width of the graphics surface in pixel screen coordinates"/>
   <arg name="height" type="uint" summary="the height of the graphics surface in pixel screen coordinates"/>  
   <arg name="display_width" type="uint" summary="the width of the Wayland’s display"/>
   <arg name="display_height" type="uint" summary="the height of the Wayland’s display "/>
   <arg name="opacity" type="fixed" summary="opacity factor"/>
   <arg name="zorder" type="int" summary="location in the z-order"/>
   <arg name="visible" type="int" summary="the visibility of the surface"/>
   <arg name="crop_x" type="fixed" summary="the cropping left insert"/>
   <arg name="crop_y" type="fixed" summary="the cropping top insert"/>
   <arg name="crop_width" type="fixed" summary="the cropping width"/>
   <arg name="crop_height" type="fixed" summary="the cropping height"/>
   <arg name="focused" type="int" summary="focused"/>
</request>
```

```
<request name="destroy">
   <arg name="id" type="string" summary="id of the display to destroy"/>
</request>
```

```
<request name="set_client_bounds">
   <description summary="sets client window bounds">
        Sets client window bounds for rendering.  The client will be rendered inside these bounds without a change to its Wayland display size
   </description>
   <arg name="id" type="string"
        summary="Id of the app"/>
   <arg name="x" type="int"
        summary="the left position of the surface in pixel screen coordinates"/>
   <arg name="y" type="int"
        summary="the top position of the surface in pixel screen coordinates"/>
   <arg name="width" type="uint"
        summary="the width of the graphics surface in pixel screen coordinates"/>
   <arg name="height" type="uint"
        summary="the height of the graphics surface in pixel screen coordinates"/>                
</request>
```

```
<request name="set_client_display_bounds">
   <description summary="sets client window bounds">
        Sets client window bounds. This will change the size of a client’s Wayland display
   </description>
   <arg name="id" type="string"
        summary="Id of the app"/>
   <arg name="width" type="uint"
        summary="the width of an app’s Wayland display"/>
   <arg name="height" type="uint"
        summary="the height of an app’s Wayland display"/>                
</request>
```

```
<request name="set_client_focus">
    <description summary="sets a client to be the focused app" /> </description>
    <arg name="id" type="string" summary="Id of the app to focus"/>
</request>
```

```
<request name="get_properties">
   <arg name="id" type="string" summary="id of the client or group"/>
</request>
```

```
<request name="get_focused_client">
   <description summary="get the focused client id">
</request>
```

```
<request name="get_clients">
   <description summary="returns a list of client ids">
</request>
```

```
<request name="set_owner">
   <arg name="id" type="string" summary="id of the app"/>
   <arg name="owner" type="int" summary="the owner id"/>
<request>
```

```
<request name="get_owner">
   <arg name="id" type="string" summary="id of the app"/>
</request>
```


### Events

```
<event name="client_properties">
   <arg name="id" type="string" summary="Id of the app"/>
   <arg name="x" type="int" summary="the left position of the surface in pixel screen coordinates"/>
   <arg name="y" type="int" summary="the top position of the surface in pixel screen coordinates"/>
   <arg name="width" type="uint" summary="the width of the graphics surface in pixel screen coordinates"/>
   <arg name="height" type="uint" summary="the height of the graphics surface in pixel screen coordinates"/>                
   <arg name="opacity" type="fixed" summary="opacticty factor"/>
   <arg name="zorder" type="int" summary="location in the z-order"/>
   <arg name="visible" type="int" summary="the visibility of the surface"/>
   <arg name="crop_x" type="fixed" summary="the cropping left insert"/>
   <arg name="crop_y" type="fixed" summary="the cropping top insert"/>
   <arg name="crop_width" type="fixed" summary="the cropping width"/>
   <arg name="crop_height" type="fixed" summary="the cropping height"/>
   <arg name="textured" type="int" summary="boolean for whether should use textured graphics (fbo or video) or not"/>
</event>
```

```
<event name="focused_client">
   <description summary="sent in reply to a get_focused_client request">
        Returns the focused client id.  Empty string means no focused client
   </description>
   <arg name="id" type="string" summary="focused client id"/>
</event>
```

```
<event name="clients">
   <description summary="sent in reply to a get_clients request">
        Returns list of clients
   </description>
   <arg name="id" type="string" summary="comma separated list of client ids"/>
</event>
```

```
<event name="client_connected">
   <description summary="sent when an app is connected to a Wayland display">
   </description>
   <arg name="id" type="string" summary="app / client id"/>
</event>
```

```
<event name="client_disconnected">
   <description summary="sent when an app is disconnected from a Wayland display">
   </description>
   <arg name="id" type="string" summary="app / client id"/>
</event>
```

```
<event name="client_owner">
   <description summary="sent for the response of get_owner">
   </description>
   <arg name="id" type="string" summary="app / client id"/>
   <arg name="owner" type="int" summary="owner id"/>
</event>
```



# Thunder Interfaces
## IWindowManager Interface

### Notification Methods


| Method Name | Arguments | Description |
|----------|----------|----------|
| onConnected | appInstanceId - string | Triggered when an app is connected to a Wayland display  |
| onDisconnected | appInstanceId - string | Triggered when an app is disconnected from a Wayland display |
| onReady | appInstanceId - string | Triggered when an app has made its first graphics visible on a Wayland display |
| onUserInactivity | minutes - integer | Triggered when a device has been inactive for a period of time. This event is broadcasted at the frequency specified by setInactivityInterval if the device is not active. The default frequency is 15 minutes. |
| onFocus| appInstanceId - string | Sent when the app receives focus |
| onBlur | appInstanceId - string | Sent when the app removes focus |
| onVisible | appInstanceId - string | Sent when the app becomes visible |
| onHidden | appInstanceId - string | Sent when the app becomes hidden|


### Interface Methods

| Method Name | In Parameters | Returns | Description |
|----------|----------|----------|----------|
| createDisplay | appInstanceId - string <br><br> displayName - string <br><br> displayWidth - integer <br><br> displayHeight - integer <br><br> virtualWidth - integer <br><br> virtualHeight - integer <br><br> ownerId (optional) - integer | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | Creates a display for an application to connect to <br><br> If the optional ownerId is set then the Window Manager will set the Wayland socket owner to the ownerId value. |
| setFocus | appInstanceId - string | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | Sets the focus to the app with the app id |
| setVisible | appInstanceId - string <br><br> visible - boolean | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | Sets the visibility of an app |
| getApps | None | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | Returns a list of app clients connected to the window manager |
| addKeyIntercepts | appInstanceId - string <br><br> keyCode- integer <br><br> modifiers - array of string with modifier names ("shift", "alt", "ctrl", etc) <br><br> focusOnly - boolean - only intercept the key if the app is focused <br><br> propagate - boolean - send the key down to other apps that are listening for this key (or not).  the focused app will receive the key first | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | Adds a key intercept to the client application specified. The keys are specified by a key code and a set of modifiers. Regardless of the application that has focus, key presses that match the key code and modifiers will be sent to the client application. |
| removeKeyIntercept | appInstanceId - string <br><br> keyCode- integer <br><br> modifiers - array of string with modifier names ("shift", "alt", "ctrl", etc) | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | emoves a key intercept |
| generateKey | appInstanceId - string <br><br> keyCode- integer <br><br> modifiers - array of string with modifier names ("shift", "alt", "ctrl", etc) <br><br> duration - float| returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | Triggers the key events (key press and release). |
| setZOrder | appInstanceId - string <br><br> zOrder - integer| returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | Sets the z-order of an app |
| getZOrder | appInstanceId - string | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | Returns the z-order of an app |
| enableInactivityReporting | enable - boolean | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error  | Enable inactivity reporting |
| setInactivityInterval | interval - integer (in minutes) | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error  | Sets the inactivity notification interval.  The interval is in minutes |
| resetInactivityTime | None | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error  | Resets the inactivity notification interval. |
| renderReady | appInstanceId - string | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error  |  Returns true if the application has rendered first frame, false if it has not yet. <br><br> This will return the desired value for onReady |
| enableDisplayRender | appInstanceId - string <br><br> enable - boolean | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | This will enable/disable the rendering of a Wayland display in the window manager.  The default value is true (enabled) <br><br> When switching between disabled → enabled then the window manager will send a new onReady event on first frame <br><br> A display's render will be disabled when in a suspended state. |


## Overlays
The window manager allows for overlays of a privileged app by setting a flag on a Wayland surface.  By default, all applications are rendered by the window manager as standard clients in their given z-order.  However, privileged applications have the ability to create an overlay Wayland surface.  This ability provides the system user interface to have a common look and feel by allowing a controlling app to render the main UI experience plus any dialogs or popups. 

 

Alternatively, a controlling app can have business logic to display other applications as overlays by using the available window manager APIs.  Both approaches are supported.

 

If the controlling (or privileged) application designates one of its surfaces as an overlay then the RDK window manager will use virtual embedded compositors to properly show the overlay.  Virtual embedded compositors allows a Wayland client (e.g. the controlling application) to connect to a single Wayland display.  Some of the client’s surfaces can be added to one virtual embedded compositor and others can be added to another one.  By default, virtual embedded compositors will not be used.  However, if an application chooses to mark one of its surfaces as an overlay surface then the RDK window manager will create two virtual embedded compositors from the Wayland compositor that the application is connected to.  The main UI (or standard surfaces) will be grouped with one virtual embedded compositor, and the overlay surface will be added to a second virtual embedded compositor.  The virtual embedded compositor for the standard surfaces will be rendered in the specified z-order for the client.  The virtual embedded compositor for the overlays will be rendered after all the other application Wayland compositors are rendered.  Please note the focus rules for the overlay surface for key input.

<img width="735" height="475" alt="image" src="https://github.com/user-attachments/assets/c498e822-5de0-47d1-b523-211737e68a73" />

## Watermarking
By default, watermarking is not enabled on a video surface.  If watermarking is enabled on a Firebolt video surface then that video surface is moved into its own virtual embedded compositor.  The z-order of the standard surface (for graphics) and the Firebolt video surface is specified by the Firebolt surface’s z-order value.

If watermarking is enabled for a Firebolt video surface then the RDK window manager will render the virtual embedded compositor (in the correct z-order) and then it will next render the watermark on top of it.


## Graphics Windows
Graphical windows are Wayland displays that allow Wayland clients to connect to them.  All the available properties for graphical windows can be found in the API section.



## Firebolt Video Surfaces
A controlling (or privileged) application has the ability to create Firebolt video windows using the firebolt_shell Wayland interface.  If the application calls get_firebolt_video_surface then the Firebolt shell will turn the wl_surface into a firebolt_surface wrapper around a hardware video surface.  The RDK window manager will also allow watermarking to be rendered over a video surface.  


## Key Handling
The window manager allows for privileged applications to register for key events that they may be interested in even if they are not the focused application.  By default, all key events go to the currently focused application.  However, an application can request to intercept a key if desired.  If the key is intercepted then the focused app will not receive the key event unless if it intercepts the key as well.
