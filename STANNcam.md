# Initializing STANNcam
To start using STANNcam i recommend creating a new dedicated persistent camera object,  
or you can also use any Persistent manager object you have.

## stanncam_init(game_w, game_h, resolution_w, resolution_h, gui_w, gui_h)
Initializes stanncam with different resolutions  
|Argument|Type|Description|
|-|-|-|
|game_w, game_h|Integer|The size of the actual game, this will be scaled up to match the resolution|
|[resolution_w], [resolution_h]|Integer|The window resolution<br> **Default:** same as game_w & game_h|
|[gui_w], [gui_h]|Integer|The GUI resolution, can be independent of the game res <br> **Default:** same as game_w & game_h|  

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
|resolution_w, resolution_w|Integer|The new display resolution|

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
*Returns*: Boolean

## stanncam_fullscreen_ratio_compensate()
If *fullscreen* and *keep aspect ratio* are both turned on
Then the game wouldn't match the display resolutions, and so when drawing the game there would be a lot of black space on the right of the screen.
This methods returns half of that empty space, so the drawing can be offset and appear in the middle of the screen  
The `stanncam.draw` method already uses this by default, so it's rarely needed  
*Returns*: Float

## stanncam_set_gui_resolution(gui_w,gui_h)
Changes the GUI resolution of the game.
it also updates `global.gui_w` & `global.gui_h`
|Argument|Type|Description|
|-|-|-|
|gui_w, gui_w|Integer|The new GUI resolution|


## stanncam_get_gui_scale_x()
## stanncam_get_gui_scale_y()
How much bigger the GUI resolution is from the game resolution  
*Returns*: Float 

## stanncam_get_res_scale_x()
## stanncam_get_res_scale_y()
How much bigger the Display resolution is from the game resolution  
*Returns*: Float 

# STANNcam instance methods/variables
These methods are all to get, set, and move around a STANNcam instance