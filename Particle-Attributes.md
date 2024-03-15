These are all of the possible attributes that you can set within your updateAttributes and initAttributes for each and every particle emitter that you make.<br>
(*All of these attributes are viewable from within particles.py as well.*)<br><br>
All Attributes will be represented with their name, and their settings.<br>
*Default syntax is as follows:*`["attribute_name", settings]<br>

# Attributes


## Movement Attributes

## Size Attributes
If any of these attributes are used, the left-most attribute will take priority and overwrite all other size related attributes.<br>
(The one exception to this rule is `randAdjustSize` as that doesn't set the size to a value and only adds or subtracts from it.)<br>

### `randYVelo`
-- Applies a random y velocity to the particle.<br><br>
*Settings:* `pow` or `[minPow, maxPow]` <br>
*Defaults:* `5` <br>
As an int/float, the range of random y velocities that can be applied will be from -pow to pow.<br><br>


### `randXVelo`
-- Applies a random x velocity to the particle.<br><br>
*Settings:* `pow` or `[minPow, maxPow]` <br>
*Defaults:* `5`<br>
As an int/float, the range of random x velocities that can be applied will be from -pow to pow.<br><br>


### `randVelo`
-- Applies a random x and y velocity to the particle. <sub>(This is achieved by calling randXVelo and randYVelo in one function)</sub><br><br>
*Settings:* `pow` or `[randXVelo_Settings, randYVelo_Settings]`<br>
*Defaults:* `5`<br>
As an int/float, the range of all values is set to -pow, pow. This is true for both randXVelo_Settings and randYVelo_Settings.<br>
RandXVelo_Settings and randYVelo_Settings can be treated in the same way as which you would treat them if you were just using `randXVelo` or `randYVelo`.<br><br>

### `gravity`
-- Applies gravity each frame this is called.<br><br>
*Settings:* `pow`<br>
*Defaults:* `.25`<br>
To set a terminal velocity, set the emitter's maxVelo to whatever your terminal velocity is.<br><br>




## Color Attributes
If any of these attributes are used, the left-most attribute will take priority and overwrite all other color related attributes.<br>
(The one exception to this rule is `randAdjustColor` as that doesn't set the color to a certain color and only adds or subtracts from it's r/g/b values.)<br>


## Misc