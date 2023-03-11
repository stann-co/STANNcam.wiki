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
