####Version 1.2.1
Fixes:
- Fixed issue with head/neck model that could let you see through walls at oblique angles.
- Moved aim modes 1/3/5/6/7 to common code path.
- Aim modes 6/7 now behave more like HL2/TF2 aim modes 3/4.
- Aim mode 3 now lets the weapon return to center before mouse input affects view.
- Switching aim modes no longer messes up controls

####Version 1.2
New features:
- Added a [simple head/neck model](http://www.youtube.com/watch?v=slTZtK_lj5w) to make up for the Rift's lack of position tracking.
    - Enable or disable with `vr_neckmodel`. Enabled by default, setting it to 0 disables it.
    - Neck length can be adjusted with `vr_neckmodel_up`. Default is 0.232 meters.
    - Distance between spine and eyes can be adjusted with `vr_neckmodel_forward`. Default is 0.09 meters.
- Added new aim modes.
    - Aim mode 3 now requires the cursor be returned to the center of the screen before it rotates the view.
    - Aim modes 5 and 6 were consolidated into aim mode 5, and it has been updated to function more like HL2/TF2's `vr_moveaim_mode 2`. It features partially decoupled aiming within a deadzone that moves with the view.
    - Aim mode 6 is now an implementation of HL2/TF2's default `vr_moveaim_mode 3`. This decouples viewing from aiming horizontally but keeps aiming within a deadzone. Movement is always in the direction you are looking.
    - Aim mode 7 is now an implementation of HL2/TF2's `vr_moveaim_mode 4`. This is identical to aim mode 6 except movement follows the aim direction.
    - Aim mode 8 is now a fully decoupled aiming/view mode, with view being absolute direction. You have to physically turn around in order to look behind you.
- Added support for separate horizontal and vertical deadzones.
    - `vr_aimmode_deadzone` has been replaced by `vr_aimmode_deadzone_pitch` and `vr_aimmode_deadzone_yaw` for vertical and horizontal movement respectively.
   - Deadzone maximum size has also been increased to 360 degrees for each axis.
   - Only applies to aim modes 5, 6, and 7.
- Added a mode to disable thread yielding/sleeping while idling.
    - This improves performance, but may increase power consumption or decrease system responsiveness in some cases.
    - Enable or disable with `vr_nosleep`. Enabled by default, setting it to 0 disables it.
- Added Oculus Rift debug mode.
    - Meant to aid testing/debugging and is disabled unless explicitly enabled at launch.
    - If no Rift is detected it emulates an HD DK prototypes.
    - To enable add `+set vr_ovr_debug 1` to the command line.

Fixes:
- Fixed issues with teleporting, dying in multiplayer, or loading a save game causing improper view orientation/rotations for all aim modes except 2 and 4. While a fix is still being investigated, due to limitations in the Q2 network protocol aim modes 2 and 4 may not be able to be fixed.
- Fixed the most common causes of stuttering.
- Fixed issues with HUD bouncing that occurred when looking straight up or straight down.
- Fixed bloom causing graphical corruption when adjusting the distortion scale.

Changes:
- `vr_ovr_scale` has been changed to allow explicitly using the SDK provided distortion scale. Setting it to a value less than 1 enables this behavior, and is the default for new installations.
- The near clip plane has been brought in to make weapon model clipping less obvious.
- HUD bouncing now uses spherical interpolation for more accuracy.
- HMD interface has been refactored to make it easier to add support for other HMD's.

####Version 1.1
New features:
- Added manual FOV adjustment through `vr_fov_scale`
- Added the ability to set movement relative to view direction instead of aim direction through `vr_viewmove`
- Added smoothed HUD counter-rotation to help make 2D UI elements less jarring
    - `vr_hud_bounce` controls intensity and disables it
    - `vr_hud_bounce_falloff` controls weighting and how many approximate frames it averages over

Fixes/changes:
- Fixed an issue where view offsets were being applied incorrection. This should help a lot of the problems with the world scale seeming off, although it is highly recommended that users change the HUD depth (`reset vr_hud_depth` in the console) afterwards.
- Fixed broken rendering when setting the player as left handed
- Fixed crosshair rendering for both left and center handed configuration.
- Escape now always cancels cinematics
- Using the console or the menu no longer pauses gameplay (allows head tracking for scene to prevent nausea)

####Version 1.0
Initial release.