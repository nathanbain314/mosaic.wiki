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
- --file : File of image data to save or load

## Loading reference images
The reference image will be loaded and resized to the mosaicTileWidth*numHorizontal. If a directory is passed in instead of a single image then every image in that directory will be used to generate a mosaic.

#### -p, --picture _filename_
Most image formats are supported through libvips.

## Loading input images for mosaic tiles
![](http://nathanbain.com/wikiImages/tn_input.jpg)  

Every image in the image in the directory will be shrunk and the pixel data and metadata will be saved. Any image that is too small to be shrunk to mosaicTileWidth or imageTileWidth width will be skipped over.  
  
#### -s, --spin
![](http://nathanbain.com/wikiImages/r0.jpg)
![](http://nathanbain.com/wikiImages/r1.jpg)
![](http://nathanbain.com/wikiImages/r2.jpg)
![](http://nathanbain.com/wikiImages/r3.jpg)  
If the spin setting is set then each input image will be rotated and processed four times.  
  
#### -c, --cropStyle _int_
After being shrunk the image will be cropped to the specified size. There are four crop styles:  
  
| CropStyle | Description | Cropped Image |
| --- | --- | --- |
| 0 | (default) Center: crops the center square of each input image | ![](http://nathanbain.com/wikiImages/0.jpg) |
| 1 | Entropy: crops a square based on how busy it is | ![](http://nathanbain.com/wikiImages/1.jpg) |
| 2 | Attention: uses vipsinteresting attention functionality to crop a square likely to draw human attention | ![](http://nathanbain.com/wikiImages/2.jpg) |
| 3 | All: Crops every possible square from an image | ![](http://nathanbain.com/wikiImages/3.jpg) |  

#### -f, --flip
![](http://nathanbain.com/wikiImages/f0.jpg)
![](http://nathanbain.com/wikiImages/f1.jpg)  
After everything else is done the image can also be flipped horizontally for twice as many images

#### --file _filename_
The processed image information can be saved or loaded from a data file. This allows more mosaics to be created without the lengthy task of loading and processing every image. If an existing file is loaded then it will use that data even if a different tile sizes are set.

## Building the mosaic
#### -n, --numHorizontal _int_
![](http://nathanbain.com/wikiImages/numTiles.png?)  

This sets the number of tiles spanning horizontally across the image. The number of tiles vertically will be set proportional to the dimensions of the reference image. Usually, the more tiles across the better the image will look, but the output might look more impressive with fewer tiles.  

#### -m, --mosaicTileWidth _int_ and -l, --mosaicTileHeight _int_
| mosaicTileWidth = 1 | mosaicTileWidth = 8 |   
| --- | --- |
| ![](http://nathanbain.com/wikiImages/tile2.png) | ![](http://nathanbain.com/wikiImages/tile1.png) |
| ![](http://nathanbain.com/wikiImages/circle1.png) | ![](http://nathanbain.com/wikiImages/circle2.png) |  

mosaicTileWidth will default to width/numHorizontal and mosaicTileHeight will default to mosaicTileWidth, so the default tile shape will be a square. A larger tile will better match the smaller nuances of the reference image, but a smaller tile will better match the average color of the image. Different sets of input images will work better with different tile sizes. Square tiles work well for most images, but non-square tiles can be preferable too. A directory of 1080p frames ripped from a video might be better with mosaicTileWidth=16 and mosaicTileHeight=9 for the 16:9 ratio, while a directory of portraits might look better with a 2:3 ratio.

#### -t, --trueColor
| Euclidean | de00 |   
| --- | --- |
| ![](http://nathanbain.com/wikiImages/tile1.png) | ![](http://nathanbain.com/wikiImages/trueColor.png) | 
 
By default the program uses the [sum of squares](https://en.wikipedia.org/wiki/Color_difference#Euclidean) algorithm to compute the color difference between points. This is fast both because of the computationally simple algorithm and because it can make use of [nanoflann](https://jlblancoc.github.io/nanoflann/) for a fast kdtree. The Euclidean distance is usually better at matching the shapes within the tile, but worse at matching the actual colors in the tiles, and for some images it would look better to use the [de00](https://en.wikipedia.org/wiki/Color_difference#CIEDE2000) algorithm for color difference.

#### -r, --repeat _int_
Closest distance to repeat input image in mosaic. The program will use the best image for each tile repeating as often as it needs to. Forcing it to use 