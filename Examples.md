[[Vision Testing]]
### Get the number of blobs filtered
You could use this to verify that you are getting blobs
`visionProcessor.getParticleReports().length`
### Finding the center x coordinate of a blob in pixels
To find the center of the biggest blob

`visionProcessor.getNthSizeBlob(0).center.x`