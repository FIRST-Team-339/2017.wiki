The program used in conjunction with the class VisionProcessor is called GRIP. It generates a class based on what we want the camera to look for.
## The Interface
When you start up the program, you are presented with this interface:
![](https://i.imgur.com/0W9rHix.png)

The first step to starting a GRIP project is to choose a source. You will be able to choose from multiple sources, but you will most likely be using either Webcam (USB camera), IP camera, or Image(s).

To add the axis camera to GRIP, go to add source, and select IP Camera. The format IP Camera URL is 10.3.39.XX/mjpg/video.mjpg.

Next you should be able to choose from a list of operators, located on the right. After choosing a source and operator, you will need to connect the _output node_ from the source to the _input node_ on the operator.

You can view the output of each operator and the source by pressing the eye button on the bottom of each tile.

![](https://i.imgur.com/Pn5wpU0.png)
## Generating / Exporting Code
**Before exporting a project, it is _IMPERATIVE_ that you have _Filter Contours_ as the last operator. If it does not exist, there _will_ be an error in VisionProcessor.processImage(), and if there are operators defined after it, they will _not_ be used in the robot (even if they appear to be implemented in GRIP).**

When exporting a project from GRIP into the Kilroy project, you must go to _Tools_ and _Generate Code_. To make sure that everything is set up to work with the VisionProcessor Class, the settings must be set up like this:

**Language = Java**

**Implement WPILib VisionPipeline = unchecked**

**Save Location for Kilroy 2017 = C:\Users\Robotics\2017\src\org\usfirst\frc\team339\vision\opencv**

**Save Location for Kilroy 2016 = C:\Users\Robotics\2017\src\org\usfirst\frc\team339\Vision\opencv**

**package name = org.usfirst.frc.team339.vision**

**class name = AutoGenVision.java**

This will export the file directly into the Kilroy project, and you should only need to refresh the file with f5 if you have it open in a tab. You are ready to go!