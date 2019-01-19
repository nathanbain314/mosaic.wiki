# RunMosaicPuzzle
This creates a photomosaic of non-overlapping irregular shaped images.
## options
- -p,  --picture : Image to use as reference for the photomosaic to be based on.
- -d,  --directory : Directory of images that will be used in the creation of the photomosaic. Use this option multiple times for multiple directories.
- -o,  --output : Name of output image file to be created.
- -n, --numCells : Number of cells to use in creation of image
- -a, --angleOffset : Angle to offset images by to find best rotation
- -f, --fillWeight : Bias on filling the cell when choosing the best tile
- -g, --gapfill : Do another pass to fill the gaps
- -s, --skipNearBy : Skip tiles if they nearby cells used them
- -t, --trueColor : Use [de00](https://en.wikipedia.org/wiki/Color_difference#CIEDE2000) for color difference
- -r, --renderScale : Scale for rendering the mosaic
- --recursive : Recursively search through directories for input images

## Loading reference images
#### -p, --picture _filename_
Most image formats are supported through libvips. 1,2, and 4 band images will be converted to 3 band RGB images.  

## Loading input images for mosaic tiles
#### -d, --directory _directoryname_
Every image in the directory that is large enough will be processed for use in the mosaic. 1,2, and 4 band images will be converted to 3 band RGB images. The transparent parts of an image won't be used when creating the tiles. This option can be used multiple times to use multiple directories.  

#### --recursive
Recursively search through every subdirectory in the directories for input images.

## Building the mosaic
#### -n, --numCells _int_
[![numCells](http://nathanbain.com/wikiImages/RunMosaicPuzzle/numCellsThumbnail.png)](http://nathanbain.com/wikiImages/RunMosaicPuzzle/numCells.png)

This sets the number of cells in the puzzle mosaic. The program generates a voronoi diagram with _n_ cells, and then for each cell finds the best tile to place there. More cells means more tiles which means the output will look more like the reference image, but fewer cells looks more impressive and takes less time.

#### -a, --angleOffset _double_
[![angleOffset](http://nathanbain.com/wikiImages/RunMosaicPuzzle/angleOffsetThumbnail.png)](http://nathanbain.com/wikiImages/RunMosaicPuzzle/angleOffset.png)

This sets the angle that the image is rotated by multiple times to find the best fit. If this value is greater than or equal to 360 then it will only check the original orientation, while if it 90 then it will find the best fit out of 4 different rotations. Usually, a smaller angleOffset will create a better looking output, though it will also take longer to compute.

#### -f, --fillWeight _double_
[![fillWeight](http://nathanbain.com/wikiImages/RunMosaicPuzzle/fillWeightThumbnail.png)](http://nathanbain.com/wikiImages/RunMosaicPuzzle/fillWeight.png)

To find the best tile for each cell the color difference for each pixel in the cell are added up and divided by the number of pixels used raised to the power of _fillWeight_. A higher _fillWeight_ results in more of the cell being filled up by the tile, but might also result in the color being less similar to the reference image.

#### -g, --gapFill
![gapFill](http://nathanbain.com/wikiImages/RunMosaicPuzzle/gapFill.png)

Each tile in the image is filled with the best matching tile. However, since only the edges of the cell are used to find the best fit there are gaps between the tiles in the mosaic, especially if _fillWeight_ is set to a low value. Turning on _gapFill_ will run a second pass for every tile where instead of using the cell it will use the space in-between the nearby tiles. This takes much more time but creates a much better looking mosaic.

#### -s, --skipNearBy
![skipNearby](http://nathanbain.com/wikiImages/RunMosaicPuzzle/skipNearby.png)

If this parameter is used then the program will skip tiles if surrounding cells used them. This usually creates a better looking mosaic but sometimes the colors don't match as well especially if the input directory does not have a lot of images.

#### -t, --trueColor
![trueColor](http://nathanbain.com/wikiImages/RunMosaicPuzzle/trueColor.png)

By default the program uses the [sum of squares](https://en.wikipedia.org/wiki/Color_difference#Euclidean) algorithm to compute the color difference between points. The Euclidean distance is usually better at matching the shapes within the tile, but worse at matching the actual colors in the tiles, and for some images it would look better to use the [de00](https://en.wikipedia.org/wiki/Color_difference#CIEDE2000) algorithm for color difference.

## Generating the output
#### -o, --output _filename_
This sets the name of the output filename

#### -r, --renderScale _double_
The output image will be scaled by this value when it is being created. This can be useful when a large number of cells are used since the tiles will be small.