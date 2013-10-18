### Commands:
You can access the console at any time using the ~ key and use the following commands:

- `vr_enable` - Enable Oculus Rift support
- `vr_disable` - Disable Oculus Rift support
- `vr_reset_home` - Resets the "home" position for the Rift in case it drifts.

Additionally, any of these commands can be bound to a key if you desire using the `bind` command.

### Variables
In addition to the console commands, a variety of variables exist that can be used to adjust your experience. Where possible they are compatible with RiftQuake settings. 

#### Interface

- `vr_aimmode` - Sets the current aim mode. Default is mode 6. Supported aim modes are:

Mode | Description
 --- | --- 
0 | No head tracking / default controls.
1 | Head aiming + mouse turning. 
2 | Head aiming + mouse turning/pitch. <br> **Note:** This mode is mostly broken and does not work with multiplayer. It will likely be removed in a future release.
3 | Mouse aiming. 
4 | Mouse aiming + mouse pitch. <br> **Note:** This mode is mostly broken and does not work with multiplayer. It will likely be removed in a future release.
5 | Partially decoupled view with aim confined to a deadzone on screen. <br> Equivalent to TF2/HL2 `vr_moveaim_mode 2`.
6 | Decoupled view. <br> Aim is confined to a deadzone relative to body direction with moving to the horizontal edges turning the body. <br> Movement is in the view direction. <br> Equivalent to TF2/HL2 `vr_moveaim_mode 3`.
7 | Decoupled view. <br> Aim is confined to a deadzone relative to body direction with moving to the horizontal edges turning the body. Movement is in the aim direction. <br> Equivalent to TF2/HL2 `vr_moveaim_mode 4`.
8 | Fully decoupled view/aim. <br> View is absolute - you must physically turn all the way around to look behind you.

- `vr_aimmode_deadzone_pitch` - Sets the vertical area of the mode 5/6/7 deadzone in degrees. Default is 60 degrees.
- `vr_aimmode_deadzone_yaw` - Sets the horizontal area of the mode 5/6/7 deadzone in degrees. Default is 30 degrees.
- `vr_crosshair` - Enables or disables the crosshair. Default is on, set to 0 to disable.
- `vr_crosshair_brightness` - Sets the brightness of the crosshair. Default is 75%.
- `vr_crosshair_size` - Sets the size of the crosshair. Minimum is 1 pixel, maximum is 5 pixels. Default is 3 pixels.
- `vr_hud_bounce` - Sets a scaling value for HUD counter-rotation. Default is 1, minimum is 0, maximum is 3.
- `vr_hud_bounce_falloff` - Sets the approximate number of frames used to calculate the exponential moving average used for HUD counter-rotation. Default is 10, minimum is 0, maximum is 60.
- `vr_hud_depth` - Sets the projected depth of the HUD and all 2D UI elements. Minimum is 0.25, maximum is 250. Default is 0.5. Units are approximately meters.
- `vr_hud_fov` - Sets the horizontal field of view of the HUD. Default is 65 degrees.
- `vr_hud_transparency` - Enables or disables transparency on the 2D UI elements. Default is disabled, set to 1 to enable.

#### VR Properties

- `vr_fov_scale` - Allows manual adjustment of the FOV. Default is 1.0 (no scaling), minimum is 0.5, maximum is 2.0. 
- `vr_ipd` - Set the prefered inter-pupillary distance in millimeters. Default is the value set in your user profile, or 64mm if not set.
- `vr_neckmodel` - Enables or disables the head/neck model. Default is enabled, set to 0 to disable.
- `vr_neckmodel_forward` - Sets the forward distance from the spine to the eyes in meters. Default is 0.09 meters.
- `vr_neckmodel_up` - Sets the vertical length of the neck in meters. Default is 0.232 meters.
- `vr_viewmove` - Sets player movement to follow the view direction instead of the aim direction. Default is disabled, set to 1 to enable.

#### System

- `vr_autoenable` - Automatically enable the Rift when possible.
- `vr_motionprediction` - Sets the amount of time used for motion prediction. Set to zero to disable, maximum time is 75ms. Default is 40ms.
- `vr_nosleep` - Prevents yielding while waiting to improve performance. Default is enabled, set to 0 to disable.

#### Oculus Rift Specific

- `vr_ovr_chromatic` - Enables or disables chromatic aberration correction. Default is enabled, set to 0 to disable.
- `vr_ovr_debug` - Enables a debug mode that force enables Oculus Rift support even if the device fails. Default is disabled, and to enable it you must launch the game with `+set vr_ovr_debug 1` added to the command line.
- `vr_ovr_driftcorrection` - Enables or disables magnetic drift correction. If available it will use the calibration information set in your user profile, otherwise it will perform an automatic calibration. Default is enabled, set to 1 to enable.
- `vr_ovr_scale` - Sets the distortion compensation scaling factor. Values between 1.0 and 2.0 inclusive are valid, and values below 1.0 sets it to scale to the edge of the screen.

#### Non-VR specific

- `hand` - Sets the hand that the player holds the weapon in. Default is 0, which is right handed, but also supports 1 (left handed) and 2 (no view weapon).
- `gun_z` - Adjusts the distance from the player that the view model is drawn at. Default is 0, negative values are closer, positive values are further.