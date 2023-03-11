# Installation
Go to the [Releases tab](https://github.com/jack27121/STANNcam/releases)  
Find the latest version and download the stanncam.yymps
In your project go to `tools > Import local package`  
Import stanncam.yymps and import the stanncam folder. Everything else is purely for the example project

# Basic setup
When using STANNcam i'd recommend making a new persistent object to manage your main camera, and drawing it to the display
But if you already have a game manager object, you can use that as well.

## Create event
```gml
//If you have resolution settings saved as an external file,  
//you can load them and use when initializing stanncam
stanncam_init(320,240,1920,1080);
global.main_camera = new stanncam(obj_player.x,obj_player.y,global.game_w,global.game_h);
global.main_camera.follow = obj_player; //will follow the player object
```

## Post-Draw event
The application surface is turned off so if you want your main camera to show up,  
you need use it's draw method in the post-draw event
```gml
//Here you also have the option to apply shaders before the cameras content is drawn.
//Or if you have a special parralax background object in your room you could draw it first
global.main_camera.draw(0,0);
```

## Draw GUI
if you want GUI elements drawn in the corners of the screen,  
you can use global.gui_w & global.gui_h to get the coordinates right
```gml
//draws text in the top right corner of the screen
draw_set_halign(fa_right)
draw_text(global.gui_w,0,"I'm text in the corner");
```

***

For a more in-depth example check the example project in [Releases](https://github.com/jack27121/STANNcam/releases)