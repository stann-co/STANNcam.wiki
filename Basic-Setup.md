# Installation

1. Go to the [Latest Release of STANNcam](https://github.com/jack27121/STANNcam/releases/latest).
1. Download the `YYMPS` file in the Assets section.
1. Import the `YYMPS` file into your GameMaker project:

    * In the top menu, go to: **Tools > Import Local Package**
    * The *Import Resources* window will pop up, add everything from the **STANNcam** folder

> [!NOTE]
> The STANNcam `YYMPS` file also contains a few detailed examples on how to set up using **STANNcam**.
> If you want to test STANNcam yourself before using it in your project, select **Import all resources to a new project** when importing STANNcam. This will import the STANNcam examples to a new project, leaving your current project unaffected.

# Basic Setup

When using STANNcam it's recommended to use a [persistent](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Instances/Instance_Variables/persistent.htm) controller object to manage your main camera, and drawing it to the display.

If you already have a persistent game manager object, you can use that as well.

## Create Event

```gml
// If you have resolution settings saved as an external file,
// you can load them and use it here when initializing STANNcam
stanncam_init(320, 240, 1920, 1080);
global.main_camera = new stanncam(obj_player.x, obj_player.y, global.game_w, global.game_h);
global.main_camera.follow = obj_player; // This will follow the player object
```

## Post-Draw Event

STANNcam disables drawing the [`application_surface`](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Drawing/Surfaces/application_surface.htm) automatically once it's initiated.

The `application_surface` is turned off so if you want your camera to show up, you need to use one of its [`.draw*()`](https://github.com/jack27121/STANNcam/wiki/STANNcam-Instance#drawing) methods in the Post-Draw Event.

```gml
// Here you also have the option to apply shaders before the camera's content is drawn.
// Or if you have a special parallax background object in your room you could draw it first.
global.main_camera.draw(0, 0);
```

## Draw GUI

If you want GUI elements drawn relative to the sides of the screen, in the corners of the screen, you can use `global.gui_w` and `global.gui_h` to get the coordinates right.

```gml
// Draws text in the bottom-right corner of the screen
var _padding = 10;
draw_set_halign(fa_right);
draw_set_valign(fa_bottom);
draw_text(global.gui_w - _padding, global.gui_h - _padding, "I'm text in the bottom-right corner");
```

# More Examples

For more in-depth examples, check the example GameMaker project in the repositiory.
