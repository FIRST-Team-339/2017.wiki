A list of the most useful operators for retro-reflective tape targeting.

### Threshold
Usually the first operator that should act on an image. It creates and outputs a binary image (Only black and white; no grayscale) showing only the colors that are inside the defined range. Groups of these colors create what we refer to as "blobs"
![](https://i.imgur.com/xiFWx0q.png)
In order to tune a threshold, you must reduce the range on both sides for all values until the object starts to disappear, then back off just a little bit for some headroom. This is the same for all threshold forms, such as HSL (Hue, Saturation, Luminance), HSV (Hue, Saturation, Value), or BGR / RGB (Red, Green, Blue).
You can almost always tune a threshold to get rid any noise.
### Find Contours
The Find Contours operator will input a binary image (usually from a threshold operator) and obtain numerical data that reflects information such as area and center point from each blob detected in the image.
### Filter Contours
After finding the contours, you must set limits to what contours to keep and discard. Usually, the blobs will be filtered by area so that smaller specs of light are filtered out. However, there are many options that can be tuned further.
![](https://i.imgur.com/P4t7fL3.png)
***The operator chain MUST end with filter contours.**