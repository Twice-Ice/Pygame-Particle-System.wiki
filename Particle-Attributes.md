These are all of the possible attributes that you can set within your updateAttributes and initAttributes for each and every particle emitter that you make.<br>
(*All of these attributes are viewable from within particles.py as well.*)<br><br>
All Attributes will be represented with their name, and their settings.<br>
*Default syntax is as follows:*`["attribute_name", settings]<br>

# Attributes


## Movement Attributes

### `randYVelo`
-- Applies a random y velocity to the particle.<br><br>
*Settings:* `pow` or `[minPow, maxPow]` <br>
*Defaults:* `5` <br><br>
As an int/float, the range of random y velocities that can be applied will be from -pow to pow.<br><br>


### `randXVelo`
-- Applies a random x velocity to the particle.<br><br>
*Settings:* `pow` or `[minPow, maxPow]` <br>
*Defaults:* `5`<br><br>
As an int/float, the range of random x velocities that can be applied will be from -pow to pow.<br><br>


### `randVelo`
-- Applies a random x and y velocity to the particle. <sub>(This is achieved by calling randXVelo and randYVelo in one function)</sub><br><br>
*Settings:* `pow` or `[randXVelo_Settings, randYVelo_Settings]`<br>
*Defaults:* `5`<br><br>
As an int/float, the range of all values is set to -pow, pow. This is true for both randXVelo_Settings and randYVelo_Settings.<br>
RandXVelo_Settings and randYVelo_Settings can be treated in the same way as which you would treat them if you were just using `randXVelo` or `randYVelo`.<br><br>

### `gravity`
-- Applies gravity each frame this is called.<br><br>
*Settings:* `pow`<br>
*Defaults:* `.25`<br><br>
To set a terminal velocity, set the emitter's maxVelo to whatever your terminal velocity is.<br><br>

### `randAngle`
-- Sets a random angle for later use.<br><br>
*Settings:* `angles` or `[minAngle, maxAngle]`<br>
*Defaults:* `[0, 360]`<br><br>
In this function, no velocity is applied, and this only sets a random angle that can be used in other functions.<br>
As an int/float, angles will be the single angle in which the particle's angle will be set to.<br>
As a list, the particle's angle will be set to random angles (floats) from that range (inclusive).<br><br>

### `moveOnAngle`
-- Moves based on the particle's angle.<br><br>
*Settings:* `pow`<br>
*Defaults:* `5`<br><br>

### `drag`
-- Applies drag to the particle's velocity.<br><br>
*Settings:* `pow` or `[pow, minVelo]`<br>
*Defaults:* `[.15, .2]`<br><br>
Pow is the amount of velocity to remove each frame this is called.<br>
MinVelo is the minimum speed before the particle's velocity will be automatically set to 0.<br>
If minVelo isn't defined, it will be set to pow*1.25.<br><br>

### `dragOverLife`
-- Applies different drag values over the span of the particle's life.<br><br>
*Settings:* `dragRange`<br>
*Defaults:* `[.15, .2, .5, 1, 5]`<br><br>
DragRange should be a list containing all values of drag that should be applied throughout the life of the particle.<br><br>


## Size Attributes
If any of these attributes are used, the left-most attribute will take priority and overwrite all other size related attributes.<br>
(The one exception to this rule is `randAdjustSize` as that doesn't set the size to a value and only adds or subtracts from it.)<br><br>

### `randSize`
-- Sets the size of the particle to a random size.<br>
*Settings:* `sizeRange`, `[minSize, maxSize]`<br>
*Defaults:* `10`<br><br>
If sizeRange is just an int/float, then the minSize will be set to 1 and maxSize will be set to sizeRange.<br><br>


### `randAdjustSize`
-- Randomly adjusts the size of the particle each frame.<br>
*Settings:* `[pow, minMaxSize]` or `[[minPow, maxPow], [minSize, maxSize]]` (pow and minMaxSize don't have can either be lists or floats/ints. They don't both have to be the same type.)<br>
*Defaults:* `[2, [3, 10]]`<br><br>
Pow is the power range for the size adjustments. Pow can be set with a range as well, with the structure [minPow, maxPow].<br>
minMaxSize is the manimum and maximum sizes that the particle's size can be set to from within this function.<br>
(keep in mind that if randAdjustSize is called after another size function with higher ranges than the inputed minMaxSize, then the sizes will be capped and may not behave as intended.)<br><br>


### `sizeOverLife`
-- Linearly scales the particle's size between the ranges of possible sizes based on the age of the particle.<br>
*Settings:* `sizeRange`, `[size1, size2, etc.]`<br>
*Defaults:* `[1, 10, 5, 10, 1]`<br><br>
SizeRange is the sizes that you want to scale between. If set to and int/float, then the range will be between the init size and the inputed size.<br>
If sizeRange is set to a list like in *Defaults*, then throughout the life of the particle, it will linearly scale between all of these possible sizes.<br><br>

### `sizeOverDistance`
-- Linearly scales the particle's size between the ranges of possible sizes based on the distance to the particle's emitter.<br>
*Settings:* `sizeRange`, `[size1, size2, etc.]`<br>
*Defaults:* `[100, [1, 10, 5, 10, 1]]`<br><br>
SizeRange is the sizes that you want to scale between. If set to and int/float, then the range will be between the init size and the inputed size.<br>
If sizeRange is set to a list like in *Defaults*, then throughout the life of the particle, it will linearly scale between all of these possible sizes.<br><br>

### `sizeOverVelo`
-- Linearly scales the particle's size between the ranges of possible sizes based on the velocity of the particle.<br>
*Settings:* `[maxVelo, sizeRange, veloType]` or `[maxVelo, [size1, size2, etc.], veloType]`<br>
*Defaults:* `[10, "avg", [1, 15]]`<br><br>
MaxVelo is the maximum velo at which the final size is reached. <br>
Velo type defaults to self.veloType which can be set in the emitter init. Please see [veloType](https://github.com/Twice-Ice/Pygame-Particle-System/wiki/Emitter-Peramiters#velotype) for more information.
SizeRange is the sizes that you want to scale between. If set to and int/float, then the range will be between the init size and the inputed size.<br>
If sizeRange is set to a list, then based on the velocity of the particle, it will linearly scale between all of these possible sizes.<br><br>


## Color Attributes
If any of these attributes are used, the left-most attribute will take priority and overwrite all other color related attributes.<br>
(The one exception to this rule is `randAdjustColor` as that doesn't set the color to a certain color and only adds or subtracts from it's r/g/b values.)<br><br>

### `randColor`
-- Sets the color of the particle to a random color between .<br>
*Settings:* `maxColor` or `[colorRange, colorType]` or `[[minColor, maxColor]]` or `[[minColor, maxColor], colorType]`<br>
*Defaults:* `(255, 255, 255)`<br><br>
ColorRange is the range of colors that you want randColor to choose from between. It can be just one rgb tuple, but it could also be 2 rgb tuples.<br>
With just one rgb tuple, the range will be from (0, 0, 0) to the inputed (r, g, b) tuple. With 2 rgb tuples, the range will be from (r1, g1, b1) to (r2, g2, b2).<br>
ColorType = "monotone" or "color"<br>
ColorType is an optional setting that changes how the color ranges are interpreted.<br>
If set to monotone, all of the color values will be the well, monotone.<br>
But if set to color, it will be very similar to (random.randint(0, r), random.randint(0, g), random.randint(0, b)). <br>

### `randAdjustColor`
-- Randomly adjusts the color of the particle each frame.<br>
*Settings:* `[pow, minMaxColor]` or `[[minPow, maxPow], [minColor, maxColor]]`<br>
*Defaults:* `[10, [(0, 0, 0), (255, 255, 255)]]`<br><br>
Pow is the power range for the color adjustments. Pow can be set with a range as well, with the structure [minPow, maxPow].<br>
minMaxColor is the manimum and maximum color values that the particle's color can be set to from within this function.<br>
(keep in mind that if randAdjustColor is called after another size function with higher ranges than the inputed minMaxColor, then the color values will be capped and may not behave as intended.)<br><br>


### `colorOverLife`
-- Linearly changes the particle's color values between the ranges of possible color values based on the age of the particle.<br>
*Settings:* `colorRange` or `[color1, color2, etc.]`<br>
*Defaults:* `[(255, 255, 255), (0, 0, 0)]`<br><br>
ColorRange is the color values that you want to scale between. If set to and int/float, then the range will be between the init color values and the inputed color values.<br>
If colorRange is set to a list like in *Defaults*, then throughout the life of the particle, it will linearly scale between all of these possible color values.<br><br>

### `colorOverDistance`
-- Linearly scales the particle's color values between the ranges of possible color values based on the distance to the particle's emitter.<br>
*Settings:* `[maxDist, colorRange]` or `[maxDist, [color1, color2, etc.]]`<br>
*Defaults:* `[100, [(0, 0, 0), (255, 255, 255)]]`<br><br>
ColorRange is the sizes that you want to scale between. If set to and int/float, then the range will be between the init color values and the inputed color values.<br>
If colorRange is set to a list like in *Defaults*, then throughout the life of the particle, it will linearly scale between all of these possible color values.<br><br>

### `colorOverVelo`
-- Linearly scales the particle's color values between the ranges of possible color values based on the velocity of the particle.<br>
*Settings:* `[maxVelo, colorRange, veloType]` or `[maxVelo, [color1, color2, etc.], veloType]`<br>
*Defaults:* `[100, "avg", [(0, 0, 0), (255, 255, 255)]]`<br><br>
MaxVelo is the maximum velo at which the final color values are reached. <br>
Velo type defaults to self.veloType which can be set in the emitter init. Please see [veloType](https://github.com/Twice-Ice/Pygame-Particle-System/wiki/Emitter-Peramiters#velotype) for more information.
ColorRange is the sizes that you want to scale between. If set to and int/float, then the range will be between the init color values and the inputed color values.<br>
If colorRange is set to a list, then based on the velocity of the particle, it will linearly scale between all of these possible sizes.<br><br>

## Misc

### `deleteOnColor`
-- Deletes the particle based on it's color.<br>
*Settings:* `color` or `[color, minDistance]`<br>
*Defaults:* `(0, 0, 0)`<br><br>
Color is the color at which you want to delete the particle.<br>
If color is the only setting that is set, minDistance is set to 5.<br>
MinDistance is the minimum distance you want the colors to be from your deletion color before the particle is delted.<br>
Due to other color functions not exactly scalling down to the decimal, your color might not always end at the desired color.<br>
That's why you need to calculate how far appart the colors are from each other with minDistance.<br><br>

### `deleteOnVelo`
-- Deletes the particle based on it's velocity.<br>
*Settings:* `velo`, `[velo, minDistance]`<br>
*Defaults:* `0`<br><br>
Velo is the velocity at which you want to delete the particle.<br>
If velo is the only setting that is set, minDistance is set to 2.<br>
MinDistance is the minimum distance you want the velocity to be from your deletion velocity before the particle is deleted.<br>
Due to other velocity functions not exactly scalling down to the decimal, your velocity might not always end at the desired velocity.<br>
That's why you need to calculate how far appart the velocities are from each other with minDistance.<br><br>

### `deleteOnSize`
-- Deletes the particle based on it's size.<br>
*Settings:* `size`, `[size, minDistance]`<br>
*Defaults:* `0`<br><br>
If size is the only setting that is set, minDistance is set to 1.<br>
MinDistance is the minimum distance you want the particle size to be from your deletion size before the particle is deleted.<br>

### `deleteOnDistance`
-- Deletes the particle based on it's distance from the particle emitter.<br>
*Settings:* `minDistance`<br>
*Defaults:* `100`<br><br>
If the particle is farther away than the minDistance then it is deleted.

<!-- 
### `spreadOverVelo`
--
*Settings:* ``<br>
*Defaults:* ``<br><br> -->