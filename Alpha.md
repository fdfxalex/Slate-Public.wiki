The Alpha panel is where you can make adjustments to the alpha properties of all images in the sequence.

### Background Keying
You can use color keying to create an alpha effect on your images if they do not have any alpha already. This can be useful for removing green screens.

### Colour Keying
When enabled, the background keys will be taken in to effect.

### Colour Key N
* Background Key: The colour to key alpha from.
* Key Softness: The overall softness/fuzziness of the generated mask.
* Key offset: Translate a key, can be used to offset the distance key.

### Sequence Framing
Sometimes, images may have details near the borders or you otherwise need to make sure the edges of each frame are transparent. These features can facilitate this.

### Squared Framing
The shape of the mask. If disabled, this will return a circular mask instead.

### Frame Position 
The closeness of the frame border. Modify this to move the frame mask in and out.

### Frame Width
The softness of the mask. 0.0 is hard, 1.0 is a soft mask.

### Transformed UV
If enabled, the mask will be generated using the transformed UVs. Otherwise, the UVs of the Image rectangle (in the layout) will be used.

### Frame Channels
How to apply the mask
* None - no effect
* Alpha - Apply mask to alpha channel only
* RGB - Mask will darken the colours of the image
* RGBA - The mask will darken the image and also affect the alpha channel.

### Sequence Alpha
Sometimes it is required to fade out alpha channels over the duration of the sequence, if the source art does not naturally finish. Slate always generates a linear value between 0.0-1.0 for the entire sequence, accessible within shaders.

### Grading Exponent
The "falloff", or ramp, of the masking gradient.

### Grading Channels
* None - no effect
* Alpha - Apply gradient to alpha channel only
* RGB - gradient will darken the colours of the image
* RGBA - The gradient will darken the image and also affect the alpha channel.

### Smoothstep
Can be considered as sequence erosion.

### Threshold Start
Min/Max boundaries. For users familiar with Smoothstep, this is the min and max value for the function, using the linear time gradient as an input, at time 0.0 (The start of the sequence)

### Threshold Max
Min/Max boundaries. For users familiar with Smoothstep, this is the min and max value for the function, using the linear time gradient as an input, at time 1.0 (The end of the sequence)

### Source
The channel/source to drive the effect
* Alpha - Use the image's alpha channel
* Brightness- Convert the image to brightness and use as a driver
* Red - Use the image's Red channel
* Green
* Blue

### Apply to
* None - no effect
* Alpha - Apply effect to alpha channel only
* RGB - effect will darken the colours of the image
* RGBA - The effect will darken the image and also affect the alpha channel.