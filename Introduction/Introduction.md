Introduction
=================================================

How it is simulated?
-------------------------------------------------
Here is a basic about how the simulation is done.

- Set a shader so the color output of the materials are based on the distance and normal
- Take a photo of the object

Shader                     |  Original                |
:-------------------------:|:-------------------------:
![Shader](Introduction/Images/ShaderImage.png?raw=false)  |  ![SonarPosition](Introduction/Images/SonarPositioning.png?raw=false)   |

- Transfer the foto information into sonar beams
- Transform the polar coordinate of the sonar beams into cartesion.
![Sonar](Introduction/Images/sonarimagephoto.png?raw=false)