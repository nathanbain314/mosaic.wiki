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
- -t, --trueColor : Use [de00](https://en.wikipedia.org/wiki/Color_difference# CIEDE2000) for color difference
- -m, --mosaicTileWidth : Maximum tile width for generating mosaic
- -l, --mosaicTileHeight : Maximum tile height for generating mosaic
- -i, --imageTileWidth : Tile width for generating image
- --file : File of image data to save or load

## Loading reference images
The reference image will be loaded and resized to the mosaicTileWidth*numHorizontal. If a directory is passed in instead of a single image then every image in that directory will be used to generate a mosaic.

## Loading input images for mosaic tiles
Every image in the image in the directory will be shrunk and the pixel data and metadata will be saved. Any image that is too small to be shrunk to mosaicTileWidth or imageTileWidth width will be skipped over.
#### Spin
If the spin setting is set then each input image will be rotated and processed four times
#### Crop Styles
After being shrunk the image will be cropped to the specified size. There are four crop styles:  
&nbsp;&nbsp;&nbsp;&nbsp;0. (default) Center: crops the center square of each input image     
&nbsp;&nbsp;&nbsp;&nbsp;1. Entropy: crops a square based on how busy it is     
&nbsp;&nbsp;&nbsp;&nbsp;2. Attention: uses vipsinteresting attention functionality to crop a square likely to draw human attention     
&nbsp;&nbsp;&nbsp;&nbsp;3. All: Crops every possible square from an image 
#### Flip
After everything else is done the image can also be flipped horizontally and saved as well if the flip setting is set

