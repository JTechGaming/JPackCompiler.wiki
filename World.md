The world namespace contains all stdlib functions responsible for executing functions with effect to a world.
These are:
* [setBlock](setBlock)
* fill
* setBlockMode
* addBorderDistance
* addBorderDistanceOverTime
* setBorderDistance
* setBorderDistanceOverTime
* setBorderCenter
* getBorderDistance (*)
* blockMatches
* placeStructure
* placeJigsaw
* placeJigsawInDimension

### setBlock

The setBlock command looks like this:
```
void setBlock(int x, int y, int z, string block)
```
It has the following arguments:
* int    x     -> the integer X target position where the block should be set
* int    y     -> the integer Y target position where the block should be set
* int    z     -> the integer Z target position where the block should be set
* string block -> the identifier of the block you want to set the position to. (e.g. "minecraft:stone")