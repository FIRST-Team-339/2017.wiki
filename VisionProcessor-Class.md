The VisionProcessor class extends AutoGenVision: the code generated from GRIP. The purpose of it is to simplify the processing, sorting, and calculations for general purposes.
### Creating the Object
When you create the VisionProcessor object, you will have to either input the IP for the camera (usually 10.3.39.11) WITHOUT the .mjpeg extension. This is because the CameraServer will pick up the camera for vision, and streaming to the driver station. Or, you will input the USB camera ID. 0 will pick up the default camera, and 1, 2, etc. are the alternates.

You will then select which model camera you are using, for post-processing calculations.

**If you want to stream the camera to the driver station, DO NOT add it to the camera server anywhere else. It does this automatically by just creating the class.**

### Processing an Image
In order to take and image from the camera and process it, you will only need to call VisionProcessor.processImage(). This will do that, and sort the contours from largest to smallest, which you can retrieve with VisionProcessor.getParticleReports().

### ParticleReport Class
There is a sub-class inside VisionProcessor, called ParticleReport. This is simply a way to store information for each blob after processing.