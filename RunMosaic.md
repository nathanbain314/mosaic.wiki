# RunMosaic
This creates a photomosaic and saves it as either a single image or a zoomable image.
## options
- -p,  --picture : Image to use as reference for the photomosaic to be based on. A directory can also be used, in which case every image in that directory will be turned into a mosaic and saved in the output directory.
- -d,  --directory : Directory of images that will be used in the creation of the photomosaic. Use this option multiple times for multiple directories.
- -o,  --output : Name of photomosaic to be created. If the name ends in an image format ( e.g., .png, .jpg ) then the mosaic will be saved as a single image. Otherwise the image tiles will be placed in a directory with the output name and an html file with the output name will be generated.
- -n, --numHorizontal : Number of tiles horizontally
- -r, --repeat : Closest distance to repeat image. This is the closest distance that the same image can be used in the mosaic
- -c, --cropStyle : What cropStyle to use. 0 = center, 1 = entropy, 2 = attention, 3 = all possible crops
- -s, --spin : Rotate the input images four times
- -f, --flip : Flip each image to create twice as many images
- -t, --trueColor : Use [de00](https://en.wikipedia.org/wiki/Color_difference#CIEDE2000) for color difference
- -m, --mosaicTileWidth : Maximum tile width for generating mosaic
- -l, --mosaicTileHeight : Maximum tile height for generating mosaic
- -i, --imageTileWidth : Tile width for generating image
- -q, --quiet : Limit output
- --recursive : Recursively search through directories for input images
- --file : File of image data to save or load

## Loading reference images
The reference image will be loaded and resized to the mosaicTileWidth*numHorizontal. If a directory is passed in instead of a single image then every image in that directory will be used to generate a mosaic. The input images will only be loaded and processed once instead for each image in order to save time.

#### -p, --picture _filename or directoryname_
Most image formats are supported through libvips. 1,2, and 4 band images will be converted to 3 band RGB images.  

## Loading input images for mosaic tiles
Every image in the directory will be shrunk and the pixel data and metadata will be saved. Any image that is too small to be shrunk to mosaicTileWidth or imageTileWidth width will be skipped over.  
  
#### -d, --directory _directoryname_
Every image in the directory that is large enough will be processed for use in the mosaic. 1,2, and 4 band images will be converted to 3 band RGB images. This option can be used multiple times to use multiple directories.  

#### -s, --spin
![](http://nathanbain.com/wikiImages/RunMosaic/r0.jpg)
![](http://nathanbain.com/wikiImages/RunMosaic/r1.jpg)
![](http://nathanbain.com/wikiImages/RunMosaic/r2.jpg)
![](http://nathanbain.com/wikiImages/RunMosaic/r3.jpg)  
If the spin setting is set then each input image will be rotated and processed four times.  
  
#### -c, --cropStyle _int_
After being shrunk the image will be cropped to the specified size. There are four crop styles:  
  
| CropStyle | Description | Cropped Image |
| --- | --- | --- |
| 0 | (default) Center: crops the center square of each input image | ![](http://nathanbain.com/wikiImages/RunMosaic/c0.jpg) |
| 1 | Entropy: crops a square based on how busy it is | ![](http://nathanbain.com/wikiImages/RunMosaic/c1.jpg) |
| 2 | Attention: uses vipsinteresting attention functionality to crop a square likely to draw human attention | ![](http://nathanbain.com/wikiImages/RunMosaic/c2.jpg) |
| 3 | All: Crops every possible square from an image. This only crops in relation to the mosaic tile dimensions. If an image is 1000x500 pixels, and the mosaic tiles are 4x4, then the image will be shrunk to 8x4, and 5 crops will be created ( x: 0-3, 1-4, 2-5, 3-6, 4-7 with y: 0-3 ) | ![](http://nathanbain.com/wikiImages/RunMosaic/c3.jpg) |  

#### -f, --flip
![](http://nathanbain.com/wikiImages/f0.jpg)
![](http://nathanbain.com/wikiImages/f1.jpg)  
After everything else is done the image can also be flipped horizontally for twice as many images.

#### --recursive
Recursively search through every subdirectory in the directories for input images.

#### --file _filename_
The processed image information can be saved or loaded from a data file. This allows subsequent mosaics to be created without the lengthy task of loading and processing every image. If an existing file is loaded then it will not be able to use different -d, --recursive, -c, -s, -f, -m, -l, or -i values,

## Building the mosaic
#### -n, --numHorizontal _int_
![](http://nathanbain.com/wikiImages/RunMosaic/numTiles.png?)  

This sets the number of tiles spanning horizontally across the image. The number of tiles vertically will be set proportional to the dimensions of the reference image. Usually, the more tiles across the better the image will look, but the output might look more impressive with fewer tiles.  

#### -m, --mosaicTileWidth _int_ and -l, --mosaicTileHeight _int_
| mosaicTileWidth = 1 | mosaicTileWidth = 8 |   
| --- | --- |
| ![](http://nathanbain.com/wikiImages/RunMosaic/tile2.png) | ![](http://nathanbain.com/wikiImages/RunMosaic/tile1.png) |
| ![](http://nathanbain.com/wikiImages/RunMosaic/circle1.png) | ![](http://nathanbain.com/wikiImages/RunMosaic/circle2.png) |  

mosaicTileWidth will default to width/numHorizontal and mosaicTileHeight will default to mosaicTileWidth, so the default tile shape will be a square. A larger tile will better match the smaller nuances of the reference image, but a smaller tile will better match the average color of the image. Different sets of input images will work better with different tile sizes. Square tiles work well for most images, but non-square tiles can be preferable too. A directory of 1080p frames ripped from a video might be better with mosaicTileWidth=16 and mosaicTileHeight=9 for the 16:9 ratio, while a directory of portraits might look better with a 2:3 ratio.

#### -t, --trueColor
| Euclidean | de00 |   
| --- | --- |
| ![](http://nathanbain.com/wikiImages/RunMosaic/tile1.png) | ![](http://nathanbain.com/wikiImages/RunMosaic/trueColor.png?) | 
 
By default the program uses the [sum of squares](https://en.wikipedia.org/wiki/Color_difference#Euclidean) algorithm to compute the color difference between points. This is fast both because of the computationally simple algorithm and because it can make use of [nanoflann](https://jlblancoc.github.io/nanoflann/) for a fast kdtree. The Euclidean distance is usually better at matching the shapes within the tile, but worse at matching the actual colors in the tiles, and for some images it would look better to use the [de00](https://en.wikipedia.org/wiki/Color_difference#CIEDE2000) algorithm for color difference.

#### -r, --repeat _int_
| repeat = 0 | repeat = 4 | repeat = 16 |  
| --- | --- | --- |
| ![](http://nathanbain.com/wikiImages/RunMosaic/repeat1.png?) | ![](http://nathanbain.com/wikiImages/RunMosaic/repeat2.png?) | ![](http://nathanbain.com/wikiImages/RunMosaic/repeat3.png?) | 
 
This defines the closest distance to repeat an input image in the mosaic. With the default value of 0, the program will use the best image for each tile repeating as often as it needs to. Setting higher value will force it to use a more diverse set of images and will stop it from having a large block of the same image. It won't be using the best possible tile though, so the output won't match the reference as well as a low repeat value. Using this also takes more time to generate the mosaic.

## Generating the output
#### -o, --output _filename or directory_
This can either generate an image file or a high resolution zoomable image. If the output name ends in an valid image format (most image formats are supported by libvips) then it will save it in that format. If a directory was used as input then each output image will be saved to the output directory under the same name as its reference image. A mosaic saved as a zoomable image will generate [deep zoom images](https://msdn.microsoft.com/fr-fr/library/cc645077%28v=vs.95%29.aspx) of each photo in the mosaic and combine and shrink these to build the rest of the tiles for each level. The program will save each unique tile only once and reuse it in order to save space with no duplicated tiles. Also, by generating it tile by tile a zoomable image will use very little memory. [This webpage](http://nathanbain.com/mosaic/) contains several zoomable photomosaics.

#### -i, --imageTileWidth _int_
This sets the width of the tile for generating the output image. If numHorizontal is 100 and imageTileWidth is 50, the output image will then be 5000 pixels wide, even if the mosaic tile dimensions are different. If a zoomable image is being generated then this will be ignored. 

## Miscellaneous 
#### -q, --quiet
This disables progress bars and some other output.