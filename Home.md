Pygame-Particle-System is a library to generate particle emitters/systems within pygame. Particle emitters can inherit various attributes in their update function, as well as in their initialization. Currently there is a large variety of options and settings to configure for each system enabled.<br><br>

# Basics:
To create a particle emitter you need to:
   1. Initialize the emitter.
   2. Initialize a screen to draw the particles to.
   3. Update the emitter.

The emitter has default settings set up for all settings, so a basic falling particle system will display in the top left corner if you did this properly.<br><br>

## Basic Settings:

### pos<br>
pos is the position in which you want the particle emulator to emit from.<br>
*Syntax:*
`pos = Vector2(x, y)`<br>
*Default:*
`pos = Vector2(0, 0)`<br><br>

### maxParticles<br>
maxParticles is the maximum amount of particles that can be displayed on the screen at one time.<br>
*Syntax:*
`maxParticles = int`<br>
*Default:*
`maxParticles = 100`<br><br>

### ppf<br>
ppf is the particles spawned each frame.<br>
*Syntax:*
`ppf = int`<br>
*Default:*
`ppf = 1`<br><br>

### particleLifetime<br>
particleLifetime is the amount of frames a particle will have until it is removed.<br>
*Syntax:*
`particleLifetime = int`<br>
*Default:*
`particleLifetime = 100`<br><br>

### color<br>
color is the color of all particles.<br>
*Syntax:*
`color = (r, g, b)`<br>
*Default:*
`color = (255, 255, 255)`<br><br>

### size<br>
size is the size of all particles. As all particles are circles, size is the radius.<br>
*Syntax:*
`size = float`<br>
*Default:*
`size = 10`<br><br>


## Advanced Settings:
### updateAttributes<br>
updateAttributes is the particle attributes that are applied to each particle, each time the particle emitter's update function is called.<br>
*Syntax:*<br>
`updateAttributes = [["attribute_1", settings], ["attribute_2", settings], etc.]`<br>
-- (All settings will be optional as default settings are available for **all** possible attributes.)<br>
*Default:*<br>
`updateAttributes = [["randXVelo"], ["gravity"], ["colorOverLife"]]`<br>
-- (Please see *LINK* Attributes for all possible attributes that can be applied here.)<br><br>

### initAttributes<br>
initAttributes is the particle attributes that are applied when the particles from your particle emitter are first initialized.<br>
-- (initAttributes has the exact same syntax as updateAttributes)
*Syntax:*<br>
`initAttributes = [["attribute_1", settings], ["attribute_2", settings], etc.]`<br>
-- (Just like for updateAttributes, all settings will be optional as default settings are available for **all** possible attributes.)<br>
*Default:*<br>
`initAttributes = []` (There isn't any initAttributes by default.)<br>
-- (Again, please see *LINK* Attributes for all possible attributes that can be applied here.)<br><br>


## Other Settings:
### maxVelo<br>
maxVelo is the maximum amount of velocity that a particle can have at any point in time.<br>
*Syntax:*
`maxVelo = Vector2(min, max)` or `maxVelo = float`<br>
*Default:*
`maxVelo = Vector2(100, 150)`<br><br>

### maxVeloAdjust<br>
maxVeloAdjust is a counteractive measure to avoid clumping when particles reach maxVelo by applying a random amount of velocity based on min and max.<br>
*Syntax:*
`maxVeloAdjust = [min, max]` (min and max can be floats or ints) or `maxVeloAdjust = minMax` (minMax will be split into a list of ranges of [-minMax, minMax].<br>
*Default:*
`maxVeloAdjust = 5`<br><br>

### cull<br>
cull is a bool for particle screen culling.<br>
*Syntax:*
`cull = bool`<br>
*Default:*
`cull = True`<br><br>