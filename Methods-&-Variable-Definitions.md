# Initializing STANNcam
To start using STANNcam i recommend creating a new dedicated persistent camera object,  
or you can also use any Persistent manager object you have.

## stanncam_init(game_w, game_h, resolution_w, resolution_h, gui_w, gui_h)
Initializes stanncam with different resolutions  
|Argument|Type|Description|
|-|-|-|
|game_w, game_h|`Integer`|The size of the actual game, this will be scaled up to match the resolution|
|[resolution_w], [resolution_h]|`Integer`|The window resolution<br> **Default:** same as game_w & game_h|
|[gui_w], [gui_h]|`Integer`|The GUI resolution, can be independent of the game res <br> **Default:** same as game_w & game_h|  

**Example**:
```gml
stanncam_init(320,240,1920,1080);
//gui by default is identical to the game resolution, so if that's what we want we can just not specify it
```

It also sets these global variables which you can use throughout your game afterwards  
|global var| description|
|-|-|
|global.game_w|Game width|
|global.game_h|Game height|
|global.res_w|Display resolution width|
|global.res_h|Display resolution height|
|global.gui_w|GUI width|
|global.gui_h|GUI height|
|global.stanncams|array with all stanncams, filled with -1 by default|

# STANNcam manager methods
These methods controls the general variables in stanncam, and stuff such as resolution and fullscreen toggling

## stanncam_set_resolution(resolution_w,resolution_h)
Changes the display resolution of the game. It scales the game up to match, so everything will still look pixel-perfect  
it also updates `global.res_w` & `global.res_h`
|Argument|Type|Description|
|-|-|-|
|resolution_w, resolution_w|`Integer`|The new display resolution|

## stanncam_toggle_fullscreen()
It toggles fullscreen for the game, and updates the resolution variables to match  
If you wanna check if the game is already in fullscreen just use `window_get_fullscreen()`

## stanncam_toggle_keep_aspect_ratio()
It toggles wether the game should maintain it's aspect ratio. *It is on by default*  
If your game res is 640x480(4:3)  
But your display resolution is 1920x1080(16:9) Then the game will be stretched out to match.
So if you don't want that you can toggle it on, this will effectively overwrite the display resolution to 1440x1080(4:3)

## stanncam_get_keep_aspect_ratio()
Returns wether the game has *keep aspect ratio* enabled  
*Example*:
```gml
if(stanncam_get_keep_aspect_ratio() == false){
	stanncam_toggle_keep_aspect_ratio()
}
```
*Returns*: `Boolean`

## stanncam_fullscreen_ratio_compensate()
If *fullscreen* and *keep aspect ratio* are both turned on
Then the game wouldn't match the display resolutions, and so when drawing the game there would be a lot of black space on the right of the screen.
This methods returns half of that empty space, so the drawing can be offset and appear in the middle of the screen  
The `stanncam.draw` method already uses this by default, so it's rarely needed  
*Returns*: `Float`

## stanncam_set_gui_resolution(gui_w,gui_h)
Changes the GUI resolution of the game.
it also updates `global.gui_w` & `global.gui_h`
|Argument|Type|Description|
|-|-|-|
|gui_w, gui_w|`Integer`|The new GUI resolution|


## stanncam_get_gui_scale_x()
## stanncam_get_gui_scale_y()
How much bigger the GUI resolution is from the game resolution  
*Returns*: `Float` 

## stanncam_get_res_scale_x()
## stanncam_get_res_scale_y()
How much bigger the Display resolution is from the game resolution  
*Returns*: `Float` 

# STANNcam instance methods/variables
## new stanncam(x,y,width,height,surface_extra_on,smooth_draw)
This creates a new stanncam instance, you can use to follow a player object or other and then display it's contents to the screen
|Argument|Type|Description|
|-|-|-|
|[x], [y]|`Float`|The camera's position <br> *By default*: both are `0`|
|[width],[height]|`Integer`|The camera's Width and Height <br>*By Default*: both equal to `global.game_w` & `global.game_h`
|[surface_extra_on]|`Boolean`|This will enable the camera to draw to an extra surface, allowing it to render itself recursively <br> *Default*: `false`|
|[smooth_draw]|`Boolean`|Wether the camera should move smoothly, or snap to nearest integer, if you want 100% pixel perfection you can set this to false, but it will be a bit stuttery if the camera moves slowly <br> *Default*: `true`|

*Example*:
```gml
stanncam_init(320,240,1920,1080);
cam1 = new stanncam(obj_player.x,obj_player.y,global.game_w,global.game_h);
cam1.follow = obj_player;
```

## Variables
These are all variables that can be gotten or set
|Variable|Type|Should use get or set|Description|
|-|-|-|-|
|x, y|`Float`|Get|camera's x & y position|
|width, height|`Integer`|Get|camera's Width  & Height|
|follow|`instance_id` / `object_id`|Get & Set|The instance for the camera to follow, if it's set to `-1` it won't follow anything<br> *Default*: `-1`|
|spd|`Float`|Get & Set|How fast the camera follows an object <br> *Default*: 10|
|spd_threshold|`Float`|Get & Set|The minimum distance the follow target is away for the speed to be in full effect <br> *Default*: `50`|
|room_constrain|`Boolean`|Get & Set|Wether the camera should be constrained to the room dimensions <br> *Default*: `false`|
|bounds_w, bounds_h|`Float`|Get & Set|The camera's bounding box width and height, for the followed object to leave before the camera starts moving <br> *Default for both*: `20`|
|width, height|`Integer`|Get|camera's Width  & Height|
|surface|`surface_id`|Get|The surface the camera draws to, if you need to do something fancy you can draw it manually|
|surface_extra_on|`Boolean`|Get & Set|Wether the camera should draw to an extra surface, allowing it to draw itself recursively|
|surface_extra|`surface_id`|Get|If `surface_extra_on` is true, this surface will copy the contents from surface at the end of every frame onto itself|

## .draw(x,y,scale_x,scale_y)
Draws the camera contents to the screen, the size will match the cameras width and height
|Argument|Type|Description|
|-|-|-|
|x, y|`Float`|The position on the display to draw the camera's view|
|[scale_x], [scale_y]|`Float`|The scale at which the camera's view should be drawn <br> *By default*: both are 1|

*Example*:
In the your camera objects post_draw event
```gml
cam1.draw(0,0);
```

## .clone()
Clones the camera instance with it's variables and returns it as a new camera instance  
*Returns*: `STANNcam instance`  

*Example*:
```gml
//creates a new camera and sets it to follow player2 instead
cam2 = cam1.clone();
cam2.follow = obj_player2;
```

## .set_size(width,height)
Sets camera size

|Argument|Type|Description|
|-|-|-|
|width, height|`Integer`|The width and height to set the camera

*Example*:
```gml
//this sets both cameras to be half the games width
//Useful if you want to do draw the game in splitscreen following two players for example
cam1.set_size(global.game_w/2,global.game_h);
cam2.set_size(global.game_w/2,global.game_h);
```

## .shake_screen(magnitude,duration)
Shakes the camera

|Argument|Type|Description|
|-|-|-|
|magnitude|`Float`|How far the camera will move when shaking in pixels|
|duration|`Integer`|For how long the camera will shake before standing still again (In frames)|

*Example*:
```gml
//when the player gets hurt the camera shakes for 2 seconds
function hurt_player(damage){
	obj_player.health-=damage
    cam1.shake_screen(10,room_speed*2)
}
```

## .move(x,y,duration)
Moves the camera to a specific location in the room. Doesn't work if it's currently following an instance

|Argument|Type|Description|
|-|-|-|
|x,y|`Float`|The coordinates to move the camera to|
|duration|`Integer`|How long it will take for the camera to move to it's new location (In frames)|

*Example*:
```gml
//Moves the camera to where the player clicks on screen
var new_x = cam1.get_mouse_x();
var new_y = cam1.get_mouse_y();
cam1.move(new_x,new_y,room_speed*0.5);
```

## .zoom(zoom,duration)
Zooms the camera in or out. <br> 
zoom `1` is default <br>
zoom `0.5` is zoomed in <br>
zoom `2` is zoomed out

|Argument|Type|Description|
|-|-|-|
|zoom|`Float`|The new zoom level|
|duration|`Integer`|How long it will take for the camera to change it's zoom level (In frames)|

*Example*:
```gml
//when holding down O the camera zooms out so you can see more of the level
if(keyboard_check_pressed(ord("O"))){
	cam1.zoom(2,room_speed*0.5);
}
if(keyboard_check_released(ord("O"))){
	cam1.zoom(1,room_speed*0.5);
}
```

## .set_speed(spd,threshold)
Sets the spd and threshold variables. 
You can also set either of the variables manually with no issues

|Argument|Type|Description|
|-|-|-|
|spd|`Float`|How fast the camera can move when following an instance|
|threshold|`Float`|The minimum distance the follow target is away for the speed to be in full effect

*Example*:
```gml
//when the holding the running button the camera also goes faster
if(keyboard_check_pressed(vk_shift)){
	cam1.set_speed(10,50)
}
else if(keyboard_check_released(vk_shift)){
	cam1.set_speed(1,10)
}
```

## .get_x()

## .get_y()
Get the camera's top left corner position.
If you need the middle of the camera use `.x` or `.y` <br>
*Returns*: `Float`

## .get_mouse_x()

## .get_mouse_y()
Mouse_x and mouse_y Do not work using stanncam so you can use these methods instead  

Gets the mouse position within the room relative to the camera  
This assumes that the camera view is drawn at the 0,0 position with no scaling.
So if you've drawn the camera at another position you need to offset this value to match  
*Returns*: `Float`  

*Example*:
```gml
//Moves the camera to where the player clicks on screen
var new_x = cam1.get_mouse_x();
var new_y = cam1.get_mouse_y();
cam1.move(new_x,new_y,room_speed*0.5);
```

## .room_to_gui_x(x)

## .room_to_gui_y(y)
Returns where the specified position in the room would be on the GUI relative to the camera
This assumes that the camera view is drawn at the 0,0 position with no scaling.
So if you've drawn the camera at another position you need to offset this value to match  
*Returns*: `Float`  

*Example*:
```gml
//draws pointer over players head on the GUI
var arrow_x = cam1.room_to_gui_x(obj_player.x);
var arrow_y = cam1.room_to_gui_y(obj_player.y);
draw_sprite(spr_arrow,0,arrow_x,arrow_y);
```

## .out_of_bounds(x,y,margin)
returns whether or not the specified position it outside the cameras view

|Argument|Type|Description|
|-|-|-|
|x,y|`Float`|The position within the room to check|
|[margin]|`Float`|The margin of the bounds to check <br> *Default*: `0`  
*Returns*: `Boolean`  

*Example*:
```gml
//When the player is outside the camera view
//An arrow is drawn at the edges of the GUI pointing towards the player
if(cam1.out_of_bounds(obj_player.x,obj_player.y,8) == true){

	var _x = cam1.room_to_gui_x(obj_player.x);
	var _y = cam1.room_to_gui_y(obj_player.y);
	
	var gui_scale_x = stanncam_get_gui_scale_x();
	var gui_scale_y = stanncam_get_gui_scale_y();
	
	_x = clamp(_x,0,cam1.width  * gui_scale_x);
	_y = clamp(_y,0,cam1.height * gui_scale_y);
	
	var dir = point_direction(_x,_y,cam1.room_to_gui_x(obj_player.x),cam1.room_to_gui_y(obj_player.y));

	draw_sprite_ext(spr_arrow,0,_x,_y,1,1,dir,-1,1);
}
```

## .destroy()
This marks the camera as destroyed, but it still exists until garbage collection gets around to it

## .is_destroyed()
Returns whether the camera is marked as destroyed or not  
*Returns*: `Boolean`