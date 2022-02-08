# VEManager Documentation

## General

**VEManager** is a mod to handle the creation and modification of **Visual Environments**. VEManager uses **Global Events** which can be dispatched from any other mod (external) or module (internal). These events trigger the user functions set inside **VEManager** which are all explained below.

Color Codes: Events, NetEvent, Functions

## General Events

VEManager:RegisterPreset

VEManager:EnablePreset

VEManager:DisablePreset

VEManager:PresetsLoaded

VEManager:SetVisibility

VEManager:UpdateVisibility

VEManager:FadeIn

VEManager:FadeTo

VEManager:FadeOut

VEManager:Lerp

## Client

\_\_init\_\_.lua | General

- RegisterVars() – _Registers all set variables_
- RegisterEvents() – _Registers all set events_
- RegisterModules() – _Registers all enabled modules_

\_\_init\_\_.lua | User Functions | g\_VEManagerClient:

- RegisterPreset( **id**, **preset** ) – _Decodes JSON preset into lua table_
  - **id** : _preset name defined in preset JSON string_
  - **preset** : _preset JSON string (through GetPreset() function)_
- EnablePreset( **id** ) – _Enables a preset and makes it visible_
- DisablePreset( **id** ) – _Disables a preset and makes it invisible_
- SetVisibility( **id, visibility** ) – _Set a preset to the given visibility and reloads the entity_
  - **visibility** : Float value
- UpdateVisibility( **id, priority, visibilityFactor** ) – _Updates the VisualEnvironmentStates directly, allowing fluid realtime changes_
  - **priority** : _VisualEnvironmentState priority_
  - **visibilityFactor:** _Float value_
- SetSingleValue( **id, priority, class, property, value** )– _Allows updating of single visual state classes_
  - **class:** _All properties listed in__as string_[https://docs.veniceunleashed.net/vext/ref/client/type/visualenvironmentstate/](https://docs.veniceunleashed.net/vext/ref/client/type/visualenvironmentstate/)
  - **property:** _All datatypes listed in as string_[https://docs.veniceunleashed.net/vext/ref/client/type/visualenvironmentstate/](https://docs.veniceunleashed.net/vext/ref/client/type/visualenvironmentstate/)
  - **value:** _Dependant on datatype property_
    - **example:** (id, priority, &#39;[**outdoorLight**](https://docs.veniceunleashed.net/vext/ref/client/type/visualenvironmentstate/#outdoorlight) **&#39;, &#39;** [**sunColor**](https://docs.veniceunleashed.net/vext/ref/client/type/outdoorlightdata/#suncolor) **&#39;,** [Vec3](https://docs.veniceunleashed.net/vext/ref/shared/type/vec3))
- FadeTo( **id, visibility, time** ) – _Fades preset to given visibility starting from 0_
- FadeIn( **id, time** ) – _FadeIn of a preset_
  - **time:** _Duration in seconds_
- FadeOut( **id, time** ) – _FadeOut of a preset_
- Lerp( **id, value, time** ) – _Fades a preset to given visibility from any starting point_
- Crossfade( **id1, id2, time** ) – _Crossfades two presets_

\_\_init\_\_.lua | Internal Functions | g\_VEManagerClient:

- GetState( **priority1, priority2, …** ) – Returns VisualEnvironmentStates for given priorities
  - **Priority1:** _priority of first state you want to get_
  - **Priority2:** _priority of second state you want to get (not required)_
  - … **:** _every additional state priority (not required)_
- InitializePresets() – _Initializes/Creates preset entities from Entity Data_
- Reload() – _Reloads the entity (disables, reenables)_
- LoadPresets() – _Converts preset JSON strings to VisualEnvironmentEntityData and fills unset value with the default values_
- GetDefaultValue() – _Gets the default value for unset values_
- CreateEntity() – _Creates an Entity and returns it with given or random GUID_
- UpdateLerp() – _Handles Fading/Lerping_
- OnUpdateInput() – _Handles Hotkeys_
- ParseValue() – _Parses JSON string values to the correct property type_

## Client \ Modules

Modules that can be loaded with VEManager to expand its features while keeping its core features intact.

## Client \ Modules \ CinematicTools (Module has migrated to VEEditor)

cinematictools.lua | General

Tool to edit VisualEnvironments live via WebUI and export presets as JSON string. Currently dependant on the [DebugGUI](https://community.veniceunleashed.net/t/debuggui-create-gui-debug-controls-with-ease/2661) mod and class to function.

cinematictools.lua | Internal Functions | g\_CinematicTools:

- GenericSeperator( **p\_Str, p\_Sep** ) – _Separates string and returns it as table_
  - **p\_Str:** _String to separate_
  - **p\_Sep:** _Separation Pattern (what to remove)_
- GenericCallback( **p\_Path, p\_Value** ) – _Updates the CinematicTools-VisualEnvironmentState_
  - **p\_Path:** _Path table_
  - **p\_Value:** _Value to be set_

## Client \ Modules \ Time

patches.lua | General

Patches components given in **patchdatatable.lua,** smoothens lights, adjusts lens flare sizes and other custom patches

patchdatatable.lua | General

Contains all tables and components to patch for the time module.

time.lua | General

Adds time handling to **VEManager**.

time.lua | Internal Functions | g\_Time:

- OnPartitionLoad() – _Runs patches and adds stars_
- OnLevelLoaded() – _Subscribes to time server and requests current time_
- OnLevelDestroy() – _Unsubscribes from time server and removes time_
- RequestTime() – _Handles time request_
- RemoveTime() – _Handles time resetting_
- ServerSync( **p\_ServerDayTime, p\_TotalServerTime** ) – _Handles sync received from server_
  - **p\_ServerDayTime:** _Current server in-game time_
  - **p\_TotalServerTime:** _Current total server in-game time_
- AddTimeToClient and AddTimeToClient( **p\_StartingTime, p\_IsStatic, p\_LengthOfDayInSeconds** ) – _Handles server time add request_
- Add( **p\_StartingTime, p\_IsStatic, p\_LengthOfDayInSeconds** ) – _Adds time to client_
  - **p\_StartingTime:** _Time to set to / start the day-night cycle in hours (24h system)_
  - **p\_IsStatic:** _Boolean (true/false)_
  - **p\_LengthOfDayInSeconds:** _Length of one in-game day in seconds_
- Run() **–** _Runs the day-night cycle through event updates_
- SetSunPosition() – _Calculates and Sets the Sun Pos according to the current time_

**Short functionality rundown:**

Client receives Time:AddTimeToClient from server Add() finds all custom day-night presets automatically and adds them to the cycle or defaults to the default presets. Add() will also set the Visual Environments to the correct visibilities and the sun position with SetSunPosition() according to the given time using Run() once. If enabled the cloud speed will be adjusted with SetSingleValue() to the length of day.  If not set to static Add() will trigger the Run() loop. Run() will do some math and set the Visual Environment visibilities to the correct visibility factors and apply them directly into the Visual Environment States via UpdateVisibility(). ServerSyncwill trigger ServerSync().

## Client \ Presets

Contains the default presets for day-night, the CinematicTools preset and an example.

## Server

Time Server | General

The time server handles the initialization and syncing part of the day-night cycle.

\_\_init\_\_.lua | Time Server (to be put into separate file) Server\Modules\time-server.lua | Internal Functions | g\_TimeServer:

- AddTime(p\_StartingTime, p\_LengthOfDayInMinutes) – _Handles NetEvent Dispatch_
- Run() – _Server Time and Client Sync via_ _Broadcast()_
- Broadcast() – _Sync broadcast via UDP_
- OnPlayerRequest() – _Sends current time to player on join_
- PauseContinue() – _Function to pause / continue the cycle_
- DisableDynamicCycle() – _Function to disable the cycle_
- ChatCommands() – _Contains chat commands_

**Short functionality rundown:**

Server receives TimeServer:AddTime AddTime() dispatches Broadcast via Broadcast() starting g\_Time:Add() on all clients. The server will now start to sync in the configured tickrate.

## Shared

Config.lua | General

The **VEManager** config file.

DebugGUI.lua | General

The [DebugGUI](https://community.veniceunleashed.net/t/debuggui-create-gui-debug-controls-with-ease/2661) class used by CinematicTools.

## Additional Information

Preset creation | for day-night (option will be added to cinematictools) for now manual change of certain values is needed

Dependency | Recommended

_outdoorLight.sunRotationX = 0_

_outdoorLight.sunRotationY = 0_

_sky.sunSize = 0.01_

_sky.sunScale = 1.5_

_sky.cloudLayer1Altitude = 500000.0_

_sky.cloudLayer1TileFactor = 0.25_

_sky.cloudLayer1Rotation = 223.52900695801_

_sky.cloudLayer1SunLightIntensity = 0.1_

_sky.cloudLayer1SunLightPower = 0.1_

_sky.cloudLayer1AmbientLightIntensity = 0.1_

_sky.cloudLayer1Color = (0.1, 0.1, 0.1)_

_sky.cloudLayer1AlphaMul = 0.5_

_sky.cloudLayer2Altitude = 5000000.0_

_sky.cloudLayer2TileFactor = 0.60000002384186_

_sky.cloudLayer2Rotation = 237.07299804688_

_sky.cloudLayer2SunLightIntensity = 1.0_

_sky.cloudLayer2SunLightPower = 5.0_

_sky.cloudLayer2AmbientLightIntensity = 1_

_sky.cloudLayer2Color = 1:1:1:_

_sky.cloudLayer2AlphaMul = 0.3_

_tonemap.tonemapMethod = 2_

_wind.windDirection =_ 211.25799560547