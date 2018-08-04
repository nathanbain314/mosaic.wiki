# RunCollage
This creates a collage of overlapping, rotated, transparent images
## options
- -p,  --picture : Image to use as reference for the photomosaic to be based on. 
- -d,  --directory : Directory of images that will be used in the creation of the photomosaic. Use this option multiple times for multiple directories.
- -o,  --output : Name of photomosaic to be created. If the name ends in an image format ( e.g., .png, .jpg ) then the mosaic will be saved as a single image. Otherwise the image will be converted into a deep zoom images (.dzi) and an html file with the output name will be generated.
- -i, --imageScale : Value to scale each input image by when generating the mosaic
- -r, --renderScale : Value to scale each input image by when rendering the output image
- -a, --angleOffset : Value to rotate each input angle by for angles between 0 and 360
- -f, --fillPercentage : Percentage of collage to fill with images
- -s, --skip : Number of times to skip over an image before using it again
- -t, --trueColor : Use [de00](https://en.wikipedia.org/wiki/Color_difference#CIEDE2000) for color difference
- --min : Min edge size of image before processing
- --max : Max edge size of image before processing
- --recursive : Recursively search through directories for input images
- --file : File of image data to save or load

## Loading reference images
#### -p, --picture _filename or directoryname_
Most image formats are supported through libvips. 1,2, and 4 band images will be converted to 3 band RGB images.  

## Loading input images for mosaic tiles  
#### -d, --directory _directoryname_
Every image in the directory that is large enough will be processed for use in the mosaic. 1,2, and 4 band images will be converted to 3 band RGB images. This option can be used multiple times to use multiple directories. An alpha mask will either be extracted from the image or be generated.

#### --min _int_
This sets the minimum edge length of an image to be used in the collage. If the width or height of an input image is less than this value then it will be ignored. This can be beneficial to use if the collage is using too many small images that are too small to see. By default there is no minimum size.

#### --max _int_
This sets the maximum edge length of an image to be used in the collage. If the width or height of an input image is greater than this value then it will be shrunk to the max size. This can be beneficial to use if large images are cluttering the collage or if the collage is taking too long to generate, since larger images take longer to process. By default there is no maximum size.

#### --recursive
Recursively search through every subdirectory in the in the directories for input images.

#### --file _filename_
The processed image information can be saved or loaded from a data file. This allows more collages to be created with the same data without the lengthy task of loading and processing every image. If an existing file is loaded then it will not be able to use different -d, --recursive, -i, -r, --min, or --max values.

## Building the collage
When building the collage, a random point will be chosen. If this point is not completely opaque, then every input image will be rotated and compared against the reference image, and whichever image and rotation best matches will be used. Subsequent images will be rendered underneath earlier images, and be visible through transparent images.

#### -a, --angleOffset _int_
![](http://nathanbain.com/wikiImages/RunCollage/angleOffset.png)  
Sets the angle that the input images will be offset by when building the collage. Each image will be rotated by this value until the rotation becomes greater than or equal to 360. This value defaults to 90, so the image will be rotated 0, 90, 180, and 270 degrees before being considered for the collage. If this value is lower the collage will look better but also take longer to generate.

#### -i, --imageScale _double_
![](http://nathanbain.com/wikiImages/RunCollage/imageScale.png)  
Sets the value that images will be scaled by before being used in the collage. The reference image will be the same size no matter what settings are used but the images used in the collage can be shrunk. The default value is 1.0 which means the input images will be the same size, but if this is less than 1.0 then the images will be shrunk to that scale. If a directory of 2448x3264 images are used to build off of a 1280x720 reference image then the resulting collage would be a single image. A scale of 0.005 - 0.02 would probably be best. Also, if the images used in the collage are smaller more images will used and the collage will generally look more like the original image.

#### -t, --trueColor
![](http://nathanbain.com/wikiImages/RunCollage/trueLincoln.png)
![](http://nathanbain.com/wikiImages/RunCollage/trueLizard.png)

By default the program uses the [sum of squares](https://en.wikipedia.org/wiki/Color_difference#Euclidean) algorithm to compute the color difference between points. The Euclidean distance is usually better at matching the shapes within the image and is faster, but worse at matching the actual colors in the image, and for some images it may look better to use the [de00](https://en.wikipedia.org/wiki/Color_difference#CIEDE2000) algorithm for color difference.

#### -f, --fillPercentage _int_
![](http://nathanbain.com/wikiImages/RunCollage/fillPercentage.png)  
The program will run until the entire collage is filled with images. This might take a while, especially since the last few spots take longer to fill. A test image to looks at could be generated in less time by having it only generate 30 percent of the collage. 

#### -s, --skip _int_
![](http://nathanbain.com/wikiImages/RunCollage/skipCollage.png)  
By default the best image will be used, which means that only a few images might be used in the collage despite a large pool of images to choose from. This value will force it to skip over an image if it was one of the last number of images used in the collage. 

## Generating the output
#### -o, --output _filename_
This can either generate an image file or a high resolution zoomable image. If the output name ends in an valid image format (most image formats are supported by libvips) then it will save it in that format. Otherwise it will generate a [deep zoom image](https://msdn.microsoft.com/fr-fr/library/cc645077%28v=vs.95%29.aspx) and html file to view it. By generating the zoomable image tile by tile it will use less memory than a smaller static image. [This webpage](http://nathanbain.com/mosaic/) contains several zoomable collages.

#### -r, --renderScale _double_
Sets the value that images will be scaled by before being rendered in the output image. If a 100x100 image is used with a renderScale of 0.5 then the image will be 50x50 in the output image. The output dimensions will be scaled by _renderScale / imageScale_, so if a 1280x720 image is used with an imageScale of 0.1 and renderScale of 0.5, the output image will be 6400x3600.