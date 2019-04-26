# Building

## Unix
Install [libvips](https://github.com/jcupitt/libvips) and [cmake](https://cmake.org).
Then you can compile the program.  
```
  cmake .  
  make  
```
### Possible bugs
You may need to add the vips shared directory path to the LD_LIBRARY_PATH variable to run the file
```
  export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib/
```
Vipsthumbnail must also be installed, so on Ubuntu it might be necessary to install from source instead of from apt-get.

## Windows
Install [mingw-w64](http://mingw-w64.org/doku.php/download/mingw-builds). At the screen with the various options for installing, choose **x86_64** as the architecture.  
Install [cmake](https://cmake.org/download/) , and at the screen where it gives choices adding it to the path, make sure to add it to the system path.  
Download the libvips w64-all binaries from the vips [download page](https://github.com/libvips/libvips/releases) and extract it. (Note: don't download the w64-web binaries as they won't compile correctly)  
Open up a MinGW-W64 terminal.   
Set an environment variable named **VIPS_INCLUDE** to be the location of the libvips folder and add the binary folder to the system path.  
```
  set VIPS_INCLUDE=C:\Users\nathanbain314\Downloads\vips-dev-w64-all-8.6.3\vips-dev-8.6  
  set PATH=%PATH%;C:\Users\nathanbain314\Downloads\vips-dev-w64-all-8.6.3\vips-dev-8.6\bin  
```
Then compile the progam. 
```
  cmake . -G "MinGW Makefiles"   
  mingw32-make  
```