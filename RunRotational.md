# RunRotationalMosaic
This creates an image out overlapping, rotated, transparent images
## options
- -p,  --picture : Image to use as reference for the photomosaic to be based on. 
- -d,  --directory : Directory of images that will be used in the creation of the photomosaic. Use this option multiple times for multiple directories.
- -o,  --output : Name of photomosaic to be created. If the name ends in an image format ( e.g., .png, .jpg ) then the mosaic will be saved as a single image. Otherwise the image will be converted into a deep zoom images (.dzi) and an html file with the output name will be generated.
- -n, --numIter : Number of iterations
- -i, --imageScale: Value to scale each input image by when generating the mosaic
- -r, --renderScale: Value to scale each input image by when rendering the output image
- -a, --angleOffset: Value to rotate each input angle by for angles between 0 and 360
