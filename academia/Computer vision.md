@20/11/2025
# Colors
Picture is a 2D sampled signal, video is 3D.
```python
[[1,2,3,4],[1,2,3,4],[1,2,3,4]] #picture :D
```
Sampling - we take in a continual signal and takes in values at a certain frequency to output a signal in discrete time form.

Quantization - we represent the analog values of the input signal in binary format (from 1 bit to 8 bits, 2^8)

## Color representation
Most popular format: RGB, oftentimes pictures are input as **BGR**
Problem: High correlation of channels

$$ Colour = r \cdot R + g \cdot G + b \cdot B $$
Every channel can be interpreted as shades of gray

Most convenient color space for interpreting color components: **HSV** 
**Hue - saturation - value**
Hue spins in a circle from 0 to 360.

Human eye better responds to value changes than to hue changes.
More info is held in luminosity (intensity)
**Chroma key** - background isolation

Color space for fast compression - **YCbCr**
Used in television :D
Chroma subsampling - Cb and Cr channels are subsidiary to the Y channel, compression is twice as much on subsidiary channels.
<span style="color:rgb(194, 220, 255)">Additional colorspaces(irrelevant): CMYK, CIELAB, YUV<br></span>
Informacije za lab izvuci sa prez za kad su lab. @REVISION

Computer graphics converts mathematical models into **matrices**
Computer vision converts matrices into some useful **information**

These 2 fields could be interpreted as opposites
Time and spacial invariability imposes that
$$ S(x(t+T)) = (Sx)(t+T)$$
Which means that the function behaves the same way during any given time.

@REVISION napravi virtual env za python 3.12 i opencv iz prez.




# FUNCTIONS

**cv2.cvtColor(image,color_space)** - converts the color space


plt.subplot(xyz) - multiple plots, where xy determines the matrix dimensionality and z position of the image

color_spaces
- cv2.COLOR_BGR2RGB









[[Academics]]