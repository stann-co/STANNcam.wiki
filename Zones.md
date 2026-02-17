<img height="230" alt="STANNcam Example Project Hallway Zones" src="https://github.com/jack27121/STANNcam/assets/46312671/4e6a4394-f249-4aec-9ab8-816b7bd1b849"/>

You can place zones within your level. When your player *(or whatever instance a stanncam is following)* enters into one of these zones, the camera will be constrained within it.

There's different zones with different sides active. So you can for example place a zone in a hallway to ensure that the camera stays between the floor and ceiling. Or at the end of a corridor to stop the camera from traveling far into the wall.

The opaque parts of the zone's sprite are the sides in which the camera will actively constrain to.

<img height="200" alt="GameMaker Asset Resource Zones" src="https://github.com/jack27121/STANNcam/assets/46312671/ef26fa68-cb9b-4d87-bb4c-31d9c6846a1e"/>

The zones can also be connected to one another, by using instance variables.

Here whilst the followed object is standing in the zone on the bottom left, both the top and right zone will also be active

<img height="400" alt="Included zones" src="https://github.com/user-attachments/assets/3b276165-54f2-44b0-8b3b-e5b8c7831183" />



The zones can be rotated by a factor of 90 degrees. Any other amount will throw an error message.
