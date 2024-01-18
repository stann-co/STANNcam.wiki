# Initializing STANNcam
To start using STANNcam I recommend creating a new dedicated persistent camera object, or you can also use any Persistent manager object you have.

&nbsp;

## stanncam_init(game_w, game_h, resolution_w, resolution_h, gui_w, gui_h, window_mode)

Initializes stanncam with different resolutions.

|Argument|Type|Description|
|-|-|-|
|game_w, game_h|`Integer`|The size of the actual game, this will be scaled up to match the resolution|
|[resolution_w]|`Integer`|The window resolution width<br> **Default:** same as `game_w`|
|[resolution_h]|`Integer`|The window resolution height<br> **Default:** same as `game_h`|
|[gui_w]|`Integer`|The GUI width resolution, can be independent of the game res<br>**Default:** Same as `game_w`|
|[gui_h]|`Integer`|The GUI height resolution, can be independent of the game res<br>**Default:** Same as `game_h`|
|[window_mode]|`STANNCAM_WINDOW_MODE`|The window mode can be either `STANNCAM_WINDOW_MODE.WINDOWED`, `STANNCAM_WINDOW_MODE.FULLSCREEN`, `STANNCAM_WINDOW_MODE.BORDERLESS`<br>**Default:** `STANNCAM_WINDOW_MODE.WINDOWED`|

**Example**:

```gml
// GUI by default is identical to the game resolution
// So if that's what we want we can just not specify it
stanncam_init(320, 240, 1920, 1080);
```

It also sets these global variables which you can use throughout your game afterwards.

|Global Var|Description|
|-|-|
|global.stanncams|Array containing all `stanncam` cameras, filled with -1 by default|
|global.game_w|Game width|
|global.game_h|Game height|
|global.res_w|Display resolution width, ie the final window size|
|global.res_h|Display resolution height, ie the final window size|
|global.gui_w|GUI width|
|global.gui_h|GUI height|
|global.window_mode|`STANNCAM_WINDOW_MODE.WINDOWED`, `STANNCAM_WINDOW_MODE.FULLSCREEN`, or `STANNCAM_WINDOW_MODE.BORDERLESS`|

&nbsp;

# STANNcam Manager Methods
These methods controls the general variables in stanncam, and stuff such as resolution and setting whether the game should be fullscreened or windowed

&nbsp;

### stanncam_set_resolution(resolution_w, resolution_h)
Changes the display resolution of the game. It scales the game up to match, so everything will still look pixel-perfect  
it also updates `global.res_w` & `global.res_h`
|Argument|Type|Description|
|-|-|-|
|resolution_w, resolution_w|`Integer`|The new display/window resolution|

&nbsp;

### stanncam_set_window_mode(window_mode)
set game to be windowed/fullscreen/borderless
it also updates `global.window_mode`
|Argument|Type|Description|
|-|-|-|
|window_mode|`STANNCAM_WINDOW_MODE`|The window mode either <br> `WINDOWED`, `FULLSCREEN`, `BORDERLESS`|

&nbsp;

### stanncam_set_windowed()
sets game to be windowed
it effectively just runs `stanncam_set_window_mode(STANNCAM_WINDOW_MODE.WINDOWED)`

&nbsp;

### stanncam_set_fullscreen()
sets game to be fullscreened
it effectively just runs `stanncam_set_window_mode(STANNCAM_WINDOW_MODE.FULLSCREEN)`

&nbsp;

### stanncam_set_borderless()
sets game to be borderless
it effectively just runs `stanncam_set_window_mode(STANNCAM_WINDOW_MODE.BORDERLESS)`

&nbsp;

### stanncam_set_keep_aspect_ratio(on_off)
It sets whether the game should maintain it's aspect ratio. *It is on by default*  
If your game res is 640x480(4:3)  
But your display resolution is 1920x1080(16:9) Then the game will be stretched out to match.
So if you don't want that you can toggle it on, this will effectively overwrite the display resolution to 1440x1080(4:3)

|Argument|Type|Description|
|-|-|-|
|on_off|`Boolean`|either enables or disables it|

&nbsp;

### stanncam_get_keep_aspect_ratio()
Returns whether the game has *keep aspect ratio* enabled  
**Returns**: `Boolean`

&nbsp;

### stanncam_fullscreen_ratio_compensate_x()
### stanncam_fullscreen_ratio_compensate_y()
If *keep aspect ratio* is turned on, and the window is wider than the resolution
Then the game wouldn't match the display resolutions, and so when drawing the game there would be a lot of black space on the right of the screen.
This methods returns half of that empty space, so the drawing can be offset and appear in the middle of the screen  
The `stanncam.draw` method already uses this by default, so it's rarely needed  
**Returns**: `Float`

&nbsp;

### stanncam_set_gui_resolution(gui_w, gui_h)
Changes the GUI resolution of the game.
it also updates `global.gui_w` & `global.gui_h`
|Argument|Type|Description|
|-|-|-|
|gui_w, gui_w|`Integer`|The new GUI resolution|

&nbsp;

### stanncam_get_gui_scale_x()
### stanncam_get_gui_scale_y()

How much bigger the GUI resolution is from the game resolution.

**Returns**: `Float`

&nbsp;

### stanncam_get_res_scale_x()
### stanncam_get_res_scale_y()

How much bigger the Display resolution is from the game resolution.

**Returns**: `Float`

&nbsp;

### stanncam_toggle_cameras_paused()

Toggles whether or not to pause the `stanncam` camera.

**Returns**: `Undefined`

&nbsp;

### stanncam_set_cameras_paused(_paused)
Sets whether or not to pause the `stanncam` camera.

|Argument|Type|Description|
|-|-|-|
|_paused|`Boolean`|Whether to pause or unpause all `stanncam` pause states|

**Returns**: `Undefined`

&nbsp;

### stanncam_toggle_cameras_paused()

Pauses each `stanncam` camera.

**Returns**: `Undefined`

&nbsp;

### stanncam_toggle_cameras_unpaused()
Unpauses each `stanncam` camera.

**Returns**: `Undefined`

&nbsp;

# STANNcam Instance Methods/Variables

### new stanncam(x, y, width, height, surface_extra_on, smooth_draw)

This creates a new stanncam instance, you can use to follow a player object or other and then display it's contents to the screen.

|Argument|Type|Description|
|-|-|-|
|[x], [y]|`Float`|The camera's position <br> *By default*: both are `0`|
|[width], [height]|`Integer`|The camera's Width and Height <br>*By Default*: both equal to `global.game_w` and `global.game_h` respectively
|[surface_extra_on]|`Boolean`|This will enable the camera to draw to an extra surface, allowing it to render itself recursively <br> *Default*: `false`|
|[smooth_draw]|`Boolean`|Whether the camera should move smoothly, or snap to nearest integer, if you want 100% pixel perfection you can set this to false, but it will be a bit stuttery if the camera moves slowly <br> *Default*: `true`|

**Example**:

```gml
stanncam_init(320, 240, 1920, 1080);
cam1 = new stanncam(obj_player.x, obj_player.y, global.game_w, global.game_h);
cam1.follow = obj_player;
```

This makes a new `stanncam`` instance, and sets it to follow the player.

&nbsp;

## Variables

These are all variables that can be gotten or set.

|Variable|Type|Should use get or set|Description|
|-|-|-|-|
|x, y|`Float`|Get|camera's x & y position|
|width, height|`Integer`|Get|camera's Width  & Height|
|offset_x, offset_y|`Integer`|Get|camera's x & y offset values|
|follow|`instance_id` / `object_id`|Get & Set|The instance for the camera to follow, if it's set to `-1` it won't follow anything<br> *Default*: `-1`|
|spd|`Float`|Get & Set|How fast the camera follows an object <br> *Default*: 10|
|spd_threshold|`Float`|Get & Set|The minimum distance the follow target is away for the speed to be in full effect <br> *Default*: `50`|
|room_constrain|`Boolean`|Get & Set|Wether the camera should be constrained to the room dimensions <br> *Default*: `false`|
|bounds_w, bounds_h|`Float`|Get & Set|The camera's bounding box width and height, for the followed object to leave before the camera starts moving <br> *Default for both*: `20`|
|bounds_dist_w, bounds_dist_h|`Float`|Get| these tell you the followed objects distance from the bounding box edges. This is useful if you wanna for example make the camera be offset to look ahead, when the player walks to the right or left
|smooth_draw|`Boolean`|Get & Set| if movement should be smooth|
|zoom_amount|`Float`|Get| the current zoom amount set by `.zoom(zoom_amount, duration)` if duration is more than 0 you can see the value gradually increase. <br>If `.smooth_draw` is turned off, you should be using `.get_zoom_x` and `.get_zoom_y` instead. To maintain pixel-perfection if you use this value to match anything  |
|x_frac, y_frac|`Float`|Get|When `smooth_draw` is on, the fractional part of the cameras x and y position is separated, so when the cameras surface is drawn it can be used to make stuff appear to move smoothly. If you want to draw sprites that move with the camera, and they appear stuttery, adding these values might help|
|anim_curve|`animation_curve_id`|Get & Set| The animation curve used when the camera moves|
|anim_curve_zoom|`animation_curve_id`|Get & Set| The animation curve used when the camera zooms in/out|
|anim_curve_size|`animation_curve_id`|Get & Set| The animation curve used when the camera is resized|
|anim_curve_offset|`animation_curve_id`|Get & Set| The animation curve used when the camera gets offset|
|debug_draw|`Boolean`|Get & Set| if enabled, it draws a visual indication of the bounding box
|surface|`surface_id`|Get|The surface the camera draws to, if you need to do something fancy you can draw it manually|
|surface_extra_on|`Boolean`|Get & Set|Wether the camera should draw to an extra surface, allowing it to draw itself recursively|
|surface_extra|`surface_id`|Get|If `surface_extra_on` is true, this surface will copy the contents from surface at the end of every frame onto itself|

&nbsp;

### .draw(x, y, scale_x, scale_y)

Draws the camera contents to the screen, the size will match the cameras width and height.

|Argument|Type|Description|
|-|-|-|
|x, y|`Float`|The position on the display to draw the camera's view|
|[scale_x], [scale_y]|`Float`|The scale at which the camera's view should be drawn <br> *By default*: both are 1|

**Example**:

In the your camera objects Post Draw Event:

```gml
cam1.draw(0, 0);
```

Or

```gml
cam1.draw(0, 0);
cam2.draw(global.width * 0.5, 0);
```

This would draw 2 cameras next to eachother, as a vertical split-screen.

&nbsp;

### .draw_part(x, y, scale_x, scale_y, left, top, width, height)

Works similar to draw_sprite_part. You can draw the camera and have it be cropped.

|Argument|Type|Description|
|-|-|-|
|x, y|`Integer`|The position on the display to draw the camera's view|
|[scale_x], [scale_y]|`Float`|The scale at which the camera's view should be drawn <br> *By default*: both are 1|
|left, top|`Integer`|The upper left corner of the camera crop|
|width, height|`Integer`|The width and height, from the left and top|

**Example**:

In the your camera objects Post Draw Event:

```gml
// Draw the camera contents cropped
cam1.draw(0, 0, 1, 1, 10, 10, 200, 200);
```

&nbsp;

### .draw_special(draw_func, x, y, surface_width, surface_height, scale_x, scale_y)

With this you can include a callback and draw anything, and still have it scaled and conform to the camera system. This could be useful if you want to draw a fancy background or foreground that conforms to the game.

|Argument|Type|Description|
|-|-|-|
|draw_func|`Function`|The draw function to use|
|x, y|`Integer`|The position on the display to draw the camera's view|
|[surface_width], [surface_height]|`Integer`|The width and height of the special surface that's created <br> *By default*: the surface size is equal to the width and height of the camera 
|[scale_x], [scale_y]|`Float`|The scale at which the camera's view should be drawn <br> *By default*: both are 1|
|left, top|`Integer`|The upper left corner of the camera crop|
|width, height|`Integer`|The width and height, from the left and top|

**Example**:

In the your camera objects Post Draw Event:

```gml
// Background is scaled up so it appears smooth when being parallaxed
parallax_background = function(){
	var _scale_x = stanncam_get_res_scale_x();
	var _scale_y = stanncam_get_res_scale_y();
	
	// Offset the camera from the middle of the room
	var _offset_x = (-cam_.get_x() - cam_.__x_frac) * _scale_x;
	var _pos_x = cam_.__x_frac - 200;
	var _pos_y = cam_.__y_frac;
	
	draw_sprite_ext_tiled(spr_bg_layer00, 0, _pos_x + (_offset_x * 0.0), _pos_y, 2, 1, _scale_x, _scale_y);
	draw_sprite_ext_tiled(spr_bg_layer01, 0, _pos_x + (_offset_x * 0.5), _pos_y, 2, 1, _scale_x, _scale_y);
	draw_sprite_ext_tiled(spr_bg_layer02, 0, _pos_x + (_offset_x * 1.0), _pos_y, 2, 1, _scale_x, _scale_y);
}

// The parallax drawing is scaled down again
var _scale_x = 1 / stanncam_get_res_scale_x();
var _scale_y = 1 / stanncam_get_res_scale_y();

// Draw a fancy parallax background before the main camera gets drawn
cam1.draw_special(parallax_background, 0, 0, global.res_w, global.res_h, _scale_x, _scale_y);
cam1.draw(0, 0);
```

&nbsp;

### .draw_surf(draw_func, x, y, surface_width, surface_height, scale_x, scale_y)

Draws the supplied surface with the proper size and scaling.

|Argument|Type|Description|
|-|-|-|
|surface|`surface_id`|The surface to draw|
|x, y|`Integer`|The position on the display to draw the camera's view|
|[scale_x], [scale_y]|`Float`|The scale at which the camera's view should be drawn <br> *By default*: both are 1|
|left, top|`Integer`|The upper left corner of the camera crop|
|width, height|`Integer`|The width and height, from the left and top|

**Example**:

In the your camera objects Post Draw Event:

```gml
// Draw the camera, and then draw a smiley on top of it in the middle of the game window
var _bg_surf = surface_create(global.game_w, global.game_h);
surface_set_target();
draw_sprite(spr_smiley, 0, global.game_w * 0.5, global.game_h * 0.5);
surface_reset_target();
cam1.draw(0, 0);
cam1.draw_surface(_bg_surf, 0, 0);
```

&nbsp;

### .clone()

Creates an exact clone of the current `stanncam` camera and returns it.

**Returns**: `STANNcam instance`

**Example**:

```gml
// Creates a new camera and sets it to follow player #2
cam2 = cam1.clone();
cam2.follow = obj_player2;
```

This will make a clone of the first camera, and set it to follow the second player.

&nbsp;

### .move(x, y, duration)

Moves the camera to a specific location in the room. Doesn't work if it's currently following an instance.

This uses `anim_curve` for the movement, you can set this to your own animation curve.

|Argument|Type|Description|
|-|-|-|
|x|`Float`|X coordinate to move the camera to|
|y|`Float`|Y coordinate to move the camera to|
|[duration]|`Float`|Duration *(in frames)* it takes for the camera to move to its new position<br> *default*: 0|

**Example**:

```gml
// Moves the camera to where the player clicks on screen
var _new_x = cam1.get_mouse_x();
var _new_y = cam1.get_mouse_y();
cam1.move(_new_x, _new_y, game_get_speed(gamespeed_fps) * 0.5);
```

&nbsp;

### .set_size(width, height, duration)

Sets camera size.

|Argument|Type|Description|
|-|-|-|
|width, height|`Integer`|The width and height to set the camera
|[duration]|`Float`|The duration it takes for the size to be changed (in frames) <br> *default*: 0|

This uses `anim_curve_size` for the animation, you can set this to your own animation curve

**Example**:

```gml
// Sets both cameras to be half the games width
cam1.set_size(global.game_w * 0.5, global.game_h);
cam2.set_size(global.game_w * 0.5, global.game_h);
```

&nbsp;

### .offset(x, y, duration)
Offsets the camera the specific amount from it's x, y position.
|Argument|Type|Description|
|-|-|-|
|x, y|`Float`|the offset amount|
|[duration]|`Float`|The duration it takes for the camera to move to its new position (in frames) <br> *default*: 0|
This uses `anim_curve_offset` for the offseting, you can set this to your own animation curve

**Example**:

In the Step Event:

```gml
// Makes the camera look ahead in the direction the player is going
if(cam1.bounds_dist_w != 0){
	if(!lookahead){
		cam1.offset(60*sign(cam1.bounds_dist_w), 0, game_get_speed(gamespeed_fps) *0.5);
		lookahead = true; 
	}
} else {
	lookahead = false;
}
```

&nbsp;

### .zoom(zoom, duration)

Zooms the camera in or out.<br>zoom `1` is default.<br>zoom `0.5` is zoomed in.<br> zoom `2` is zoomed out.

|Argument|Type|Description|
|-|-|-|
|zoom|`Float`|The new zoom level|
|[duration]|`Float`|The duration it takes for the zoom_amount to be changed (in frames)<br> *default*: 0|

**Example 1**:

```gml
// When holding down O the camera zooms out so you can see more of the level
if(keyboard_check_pressed(ord("O"))){
	cam1.zoom(2, game_get_speed(gamespeed_fps) * 0.5);
}
if(keyboard_check_released(ord("O"))){
	cam1.zoom(1, game_get_speed(gamespeed_fps) * 0.5);
}
```

**Example 2**:

```gml
// Zoom in and out using the mouse scroll wheel
var _dir = mouse_wheel_down() - mouse_wheel_up();
if(_dir != 0){
	var _zoom_amount = cam1.zoom_amount;

	_zoom_amount = clamp(_zoom_amount + _dir * 0.05, 0.1, 2);
	
	cam1.zoom(_zoom_amount, 0);
}
```

&nbsp;

### .get_zoom_x()
### .get_zoom_y()

Gets the cameras current `.zoom_amount`.

The reason it is split in two separate functions is in case you have `smooth_draw` turned off, then the zoom amount needs to be split in 2 axis to maintain pixel-perfection. If you exclusively have `smooth_draw` turned on *(which it is by default)*, you can easily grab the `.zoom_amount` value directly.

&nbsp;

### .shake_screen(magnitude, duration)

Shakes the camera.

|Argument|Type|Description|
|-|-|-|
|magnitude|`Float`|How far *(in pixels)* the camera will move when shaking at max duration|
|duration|`Integer`|For how long *(in frames)* the camera will shake before standing still again|

**Example**:

```gml
// When the player gets hurt the camera shakes for 2 seconds
function hurt_player(damage){
	obj_player.health -= damage;
	cam1.shake_screen(10, game_get_speed(gamespeed_fps) * 2);
}
```

&nbsp;

### .set_speed(spd, threshold)

Sets the spd and threshold variables. 
You can also set either of the variables manually with no issues

|Argument|Type|Description|
|-|-|-|
|spd|`Float`|How fast the camera can move when following an instance|
|threshold|`Float`|The minimum distance the follow target is away for the speed to be in full effect

**Example**:

```gml
// When holding the running button the camera also goes faster
if(keyboard_check_pressed(vk_shift)){
	cam1.set_speed(10, 50)
}
else if(keyboard_check_released(vk_shift)){
	cam1.set_speed(1, 10)
}
```

&nbsp;

### .get_x()
### .get_y()

Get the camera's top left corner position.

If you need the middle of the camera use `.x` or `.y`.

**Returns**: `Float`

&nbsp;

### .get_mouse_x()
### .get_mouse_y()

`mouse_x` and `mouse_y` do not work using STANNcam so you must use these methods instead to get the mouse position.

Gets the mouse position within the room relative to the camera.

This assumes that the camera view is drawn at the (0, 0) position with no scaling.

So if you've drawn the camera at another position you need to offset this value to match.

**Returns**: `Float`

**Example**:

```gml
// Moves the camera to where the player clicks on screen
var _new_x = cam1.get_mouse_x();
var _new_y = cam1.get_mouse_y();
cam1.move(_new_x, _new_y, game_get_speed(gamespeed_fps) *0.5);
```

&nbsp;

### .room_to_gui_x(x)
### .room_to_gui_y(y)

Returns where the specified position in the room would be on the GUI relative to the camera.

This assumes that the camera view is drawn at the 0, 0 position with no scaling.

So if you've drawn the camera at another position you need to offset this value to match.

**Returns**: `Float`

**Example**:

```gml
// Draws pointer over players head on the GUI
var _arrow_x = cam1.room_to_gui_x(obj_player.x);
var _arrow_y = cam1.room_to_gui_y(obj_player.y);
draw_sprite(spr_arrow, 0, _arrow_x, _arrow_y);
```

&nbsp;

### .out_of_bounds(x, y, margin)

Returns whether or not the position is outside the `stanncam` camera's view.

|Argument|Type|Description|
|-|-|-|
|x, y|`Float`|The position within the room to check|
|[margin]|`Float`|The margin of the bounds to check <br> *Default*: `0`|

**Returns**: `Boolean`

**Example**:

```gml
// When the player is outside the camera view,
// draw an arrow at the edges of the GUI surface pointing towards the player
if(cam1.out_of_bounds(obj_player.x, obj_player.y, 8)){

	var _x = cam1.room_to_gui_x(obj_player.x);
	var _y = cam1.room_to_gui_y(obj_player.y);
	
	var _gui_scale_x = stanncam_get_gui_scale_x();
	var _gui_scale_y = stanncam_get_gui_scale_y();
	
	_x = clamp(_x, 0, cam1.width  * _gui_scale_x);
	_y = clamp(_y, 0, cam1.height * _gui_scale_y);
	
	var _dir = point_direction(_x, _y, cam1.room_to_gui_x(obj_player.x), cam1.room_to_gui_y(obj_player.y));

	draw_sprite_ext(spr_arrow, 0, _x, _y, 1, 1, _dir, -1, 1);
}
```

&nbsp;

### .destroy()

This marks the camera as destroyed, but it still exists until garbage collection gets around to it.

&nbsp;

### .is_destroyed()

Returns whether or not the camera is marked as destroyed.

**Returns**: `Boolean`

&nbsp;

### .set_paused(paused)

Sets the `stanncam` paused state.

|Argument|Type|Description|
|-|-|-|
|paused|`Boolean`|Whether or not to pause the `stanncam`|

**Returns**: `Undefined`

**Example**:

```gml
// Toggles the game paused state and sets the stanncam camera as the same state
if(keyboard_check_pressed(vk_escape)){
	global.game_paused = !global.game_paused;
	cam1.set_paused(global.game_paused);
}
```

&nbsp;

### .get_paused()

Gets the `stanncam` paused state.

**Returns**: `Boolean`

**Example**:
```gml
// Draw GUI Event
// Draw text on the screen while the stanncam camera is paused
if(cam1.get_paused()){
	draw_text(global.game_w * 0.5, global.game_h * 0.5, $"Camera {cam1.cam_id} Paused");
}
```

&nbsp;

### .toggle_paused()
Flips the `stanncam` paused state to the opposite.

**Returns**: `Undefined`

**Example**:
```gml
// Toggles both the game pause state and stanncam camera pause state
if(keyboard_check_pressed(vk_escape)){
	global.game_paused = !global.game_paused;
	cam1.toggle_paused();
}
```
