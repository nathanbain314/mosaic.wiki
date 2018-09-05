# Tessellation file
A tessellation file is divided into three different parts:
* Shape dimensions
* Shape definition
* Shape placement

## Defining Dimensions
The file has to begin with `dimensions:` followed by multiple lines with two numbers seperated by a space. The two numbers should define the width and height of the shape relative to the tileWidth and tileHeight. Every unique shape must have their dimension defined, so a tessellation made of squares and equilateral triangles pointing up and down would begin with
```
dimensions:  
1.00000000 1.00000000  
1.00000000 0.86602540  
1.00000000 0.86602540  
```
![](http://nathanbain.com/wikiImages/RunTessellate/diagrams/dimensions.png?)  
## Defining Polygonal Shapes
A shape is defined by splitting it up into quadliterals with parallel vertical sides and listing the x values of the parallel sides and the y values of start and end of the bottom and top lines. A square would be defined as 
```
shape:
0 1 0 0 1 1
```
![](http://nathanbain.com/wikiImages/RunTessellate/diagrams/square.png)  
which says that for the area from the start of the shape to one tileWidth, the bottom line starts at zero tileHeight and ends at zero tileHeight while the top starts at one tileHeight and ends at one tileHeight. An equilateral triangle would be defined as
```
shape:
0.00000000 0.50000000 0.00000000 0.00000000 0.00000000 0.86602540
0.50000000 1.00000000 0.00000000 0.00000000 0.86602540 0.00000000
```
![](http://nathanbain.com/wikiImages/RunTessellate/diagrams/triangle.png?)  
because the bottom stays at zero for the entire shape while the top starts at zero and moves to sqrt(3)/2 at the middle point and then back to zero. For something like a rotated square the shape will need to be split at places inbetween vertices so the values at those points will have to be calculated.
```
shape:
0.00000000  0.50000000  0.86602541  0.00000000  0.86602541  1.15470053
0.50000000  0.86602541  0.00000000  0.21132487  1.15470053  1.36602540
0.86602541  1.36602540  0.21132487  0.50000000  1.36602540  0.50000000
```
![](http://nathanbain.com/wikiImages/RunTessellate/diagrams/rotatedSquare.png)  
## Defining placement of shapes:
The tessellation pattern is defined with multiple lines with seven values: the x and y starting location, the x and y offsets for horizontal placement, ththe x and y offsets for vertical placement, and the shape. A grid of squares would be defined with
```
0 0 1 0 0 1 0
```
![](http://nathanbain.com/wikiImages/RunTessellate/diagrams/gridSquares.png)  
since it starts at (0,0) andis offset by one tileWidth until it reaches the edge, and repeats that after moving one tileHeight down, with the first (zero indexed) shape being used. To create a brick pattern it would be changed to
```
0 0 1 0 0.5 1 0
```
![](http://nathanbain.com/wikiImages/RunTessellate/diagrams/gridBricks.png)  
to specify that the next row should be offset by a half of a tileWidth. 

  
## Included Tessellations
#### hexagons
![](http://nathanbain.com/wikiImages/RunTessellate/tessellationExamples/hexagons.png)  
  
#### squares
![](http://nathanbain.com/wikiImages/RunTessellate/tessellationExamples/squares.png)  
  
#### rectanglesAndSquares
![](http://nathanbain.com/wikiImages/RunTessellate/tessellationExamples/rectanglesAndSquares.png)  
  
#### trapezoidsAndSquares
![](http://nathanbain.com/wikiImages/RunTessellate/tessellationExamples/trapezoidsAndSquares.png)  
  
#### trianglesAndHexagons
![](http://nathanbain.com/wikiImages/RunTessellate/tessellationExamples/trianglesAndHexagons.png)    

#### starsAndSquares
![](http://nathanbain.com/wikiImages/RunTessellate/tessellationExamples/starsAndSquares.png)  

#### hexagonsSquaresAndTriangles
![](http://nathanbain.com/wikiImages/RunTessellate/tessellationExamples/hexagonsSquaresAndTriangles.png)  
  
#### dodecagonsHexagonsAndSquares
![](http://nathanbain.com/wikiImages/RunTessellate/tessellationExamples/dodecagonsHexagonsAndSquares.png)  
  

### Hardcoded patterns
Custom patterns that don't follow a constant repeating pattern can be hardcoded into the program by changing lib/Tessellate.c++
#### tetris
Creates a pattern of tetris shapes organized to fit the grid
![](http://nathanbain.com/wikiImages/RunTessellate/tessellationExamples/tetris.png)  

#### multisizeSquares
Creates a grid of large and small squares based on the standard deviation of the colors in the square
![](http://nathanbain.com/wikiImages/RunTessellate/tessellationExamples/multisizeSquares.png)  
  
#### multisizeTriangles
Creates a grid of large and small triangles based on the standard deviation of the colors in the triangle
![](http://nathanbain.com/wikiImages/RunTessellate/tessellationExamples/multisizeTriangles.png)  