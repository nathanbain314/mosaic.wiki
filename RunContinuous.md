# RunContinuous
This creates 64 by 64 image photomosaics made up more photomosaics and utilizes [openseadragon](http://openseadragon.github.io) to create an infinite zoom through endless mosaics.
## options
- -i,  --image : Directory of images that will be used in the creation of the photomosaic.
- -o,  --output : Name of continuous mosaic to be created.
- -r, --repeat : Closest distance to repeat image. This is the closest distance that the same image can be used in the mosaic
- -t, --trueColor : Use [de00](https://en.wikipedia.org/wiki/Color_difference# CIEDE2000) for color difference
- -m, --mosaicTileSize : Maximum tile size for generating mosaic