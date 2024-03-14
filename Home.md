Pygame-Particle-System is a library to generate particle emitters/systems within pygame. Particle emitters can inherit various attributes in their update function, as well as in their initialization. Currently there is a large variety of options and settings to configure for each system enabled.

# Basics:
***
To create a particle emitter you need to:
   1. Initialize the emitter.
   2. Initialize a screen to draw the particles to.
   3. Update the emitter.

The emitter has default settings set up for all settings, so a basic falling particle system will display in the top left corner if you did this properly.


# Basic Settings:
***
### pos
- pos is the position in which you want the particle emulator to emit from.
### maxParticles
- nil
ppf
particleLifetime
color
size

# Advanced Settings:
***
updateAttributes
initAttributes

# Other Settings:
***
maxVelo
maxVeloAdjust
cull