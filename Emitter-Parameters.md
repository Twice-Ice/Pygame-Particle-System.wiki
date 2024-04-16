# ***ALL* settings are optional and configurable.**<br><br>

# Basic Settings:

## `pos`<br>
pos is the position in which you want the particle emulator to emit from.<br>
*Syntax:*
`pos = Vector2(x, y)`<br>
*Default:*
`pos = Vector2(0, 0)`<br><br>

## `maxParticles`<br>
maxParticles is the maximum amount of particles that can be displayed on the screen at one time.<br>
*Syntax:*
`maxParticles = int`<br>
*Default:*
`maxParticles = 100`<br><br>

## `ppf`<br>
ppf is the particles spawned each frame.<br>
*Syntax:*
`ppf = int`<br>
*Default:*
`ppf = 1`<br><br>

## `particleLifetime`<br>
particleLifetime is the amount of frames a particle will have until it is removed.<br>
*Syntax:*
`particleLifetime = int`<br>
*Default:*
`particleLifetime = 100`<br>
*This setting could be set to -1 in order to achieve particles that never die.*<br><br>

## `color`<br>
color is the color of all particles.<br>
*Syntax:*
`color = (r, g, b)`<br>
*Default:*
`color = (255, 255, 255)`<br><br>

## `size`<br>
size is the size of all particles. As all particles are circles, size is the radius.<br>
*Syntax:*
`size = float`<br>
*Default:*
`size = 10`<br><br>


# Advanced Settings:

## `updateAttributes`<br>
updateAttributes is the particle attributes that are applied to each particle, each time the particle emitter's update function is called.<br>
*Syntax:*<br>
-- (All settings will be optional as default settings are available for **all** possible attributes.)<br>
`updateAttributes = [["attribute_1", settings], ["attribute_2", settings], etc.]`<br>
*Default:*<br>
`updateAttributes = [["randXVelo"], ["gravity"], ["colorOverLife"]]`<br>
-- (Please see [Attributes](https://github.com/Twice-Ice/Pygame-Particle-System/wiki/Particle-Attributes) for all possible attributes that can be applied here.)<br><br>

## `initAttributes`<br>
initAttributes is the particle attributes that are applied when the particles from your particle emitter are first initialized.<br>
-- (initAttributes has the exact same syntax and rules as updateAttributes)<br>
*Syntax:*<br>
`initAttributes = [["attribute_1", settings], ["attribute_2", settings], etc.]`<br>
*Default:*<br>
`initAttributes = []` (There isn't any initAttributes by default.)<br>
-- (Again, please see *LINK* Attributes for all possible attributes that can be applied here.)<br><br>


# Other Settings:
## `maxVelo`<br>
maxVelo is the maximum amount of velocity that a particle can have at any point in time.<br>
*Syntax:*
`maxVelo = Vector2(min, max)` or `maxVelo = float`<br>
*Default:*
`maxVelo = Vector2(100, 150)`<br><br>

## `maxVeloAdjust`<br>
maxVeloAdjust is a counteractive measure to avoid clumping when particles reach maxVelo by applying a random amount of velocity based on min and max.<br>
*Syntax:*
`maxVeloAdjust = [min, max]` (min and max can be floats or ints) or `maxVeloAdjust = minMax` (minMax will be split into a list of ranges of [-minMax, minMax].<br>
*Default:*
`maxVeloAdjust = 5`<br><br>

## `cull`<br>
cull is a bool for particle screen culling.<br>
*Syntax:*
`cull = bool` or `cull = list` <br>
*Default:*
`cull = True`<br>
Each side of the screen can have cull enabled/disabled. The structure of the list goes as follows: `[top, bottom, left, right]` with each option a bool.<br><br>

## `veloType`<br>
veloType is the way that the combined velo of x and y is handled in certain functions. <br>
*Syntax:*
`veloType = String`<br>
*Default:*
`veloType = "avg"`<br>
VeloType can be "avg" or "dom".<br>
Avg is where you average out the values of x and y.<br>
Whereas dom is the dominant value of x and y.<br>

## `spawnType` <br>
spawnType handles how particles are instantiated.<br>
*Syntax:*
`spawnType = String`<br>
*Default:*
`spawnType = "Default"` <br>
spawnType can be "Default" or "onMove".
If set to "onMove", spawnType will spawn particles depending on the velocity of it's emitter relative to ppfMaxVelo.<br>
The way that particles are spawned is also impacted by veloType.<br>
Default will spawn particles regardless of the emitter's velocity.<br>
*Note: make sure to set ppfMaxVelo > 0 otherwise an error will occur.*

## `ppfMaxVelo` <br>
ppfMaxVelo is the maximum velocity at which the maximum ppf is reached. This should only be called if spawnType is set to "onMove".<br>
*Syntax:*
`ppfMaxVelo = int`<br>
*Default:*
`ppfMaxVelo = None`<br>
ppfMaxVelo should be greater than 0.