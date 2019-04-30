
# [Tiling](#tiling)

### X
The total number of tiles to use for the Horizontal Direction

### Y
The total number of tiles to use for the Vertical Direction

### Auto-fit
Given the current number of images to use, attempt to find the best-fit solution for the layout on X,Y.

### Switch X Y
Flips the X & Y values between each other. For example, X:5 Y:3 would become X:3 Y:5

### Lay Slate
Legacy, can be used to force a full layout refresh.

### Switch Flow
By default, Slate flipbooks read from left-to-right, top-to-bottom. Switching the flow will read from top-to-bottom, left-to-right.

### Show Every
Skip every other frame in the sequence. A value of 2 will show every 2nd tile.

### Auto Layout
If enabled, attempt to rebuild the layout given the total number of images. If the Image sequence changes, this will re-build the layout automatically.

### Start Offset
Ignore all images before this index, effectively translating the sequence and removing earlier frames.

### End Offset

### Sequence Offset
An additional index translation in conjunction with Start Offset

***

# [Sprite Packing](#Packing)
In addition to grid layouts, Slate can also pack sprite sheets. This is useful when an image sequence does not have a uniform dimension, and each image can vary in size and aspect ratio.

Note for sequences that do have uniform dimensions, the results can be identical to grid based layouts.

### Sprite Pack
Pack all images in the sequence using the current settings.

### Auto Sprite Pack
Packs all images recursively to find a best-fit solution.

### Scale Elements
Can be used to progressively scale image sizes on sheet.

### Normalize Sizes
When an image sequence contains an outlying image (a file that may have incredibly large dimensions in relation to other images), that image would normally take up a majority of the available texture space.

By normalizing sizes, only aspect-ratio is used for the images, meaning each image gets a consistent coverage amount on the atlas.

### Automatic Update
Automatically update sprite packing when the source images change.


