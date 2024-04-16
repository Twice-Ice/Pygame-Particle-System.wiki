Pygame-Particle-System is a library to generate particle emitters/systems within pygame. Particle emitters can inherit various attributes in their update function, as well as in their initialization. Currently there is a large variety of options and settings to configure for each system enabled.<br><br>

# Basic Setup
## Pre-setup
   1.  _**(THIS IS VITAL)**_ set up a file called globals.py in your folder with the following code in it.<br>
```
from pygame import Rect

SCREEN_SIZE = (1600, 900)
SCREEN_RECT = Rect(0, 0, SCREEN_SIZE[0], SCREEN_SIZE[1])

#this is optional, but I like to store my fps in here alongside everything else.
FPS = 60
```

   2. Make sure main is set up. (I'm including this for beginners, if you've already got a project set up, don't worry about this.)<br>
Here is my boilerplate code that you can use:<br>
```
import pygame
from pygame import Vector2
from globals import FPS, SCREEN_SIZE
pygame.init()

doExit = False
clock = pygame.time.Clock()
screen = pygame.display.set_mode((SCREEN_SIZE))

while not doExit:
   delta = clock.tick(FPS) / 1000
   for event in pygame.event.get():
      if event.type == pygame.QUIT:
         doExit = True #lets you quit parogram
   screen.fill((0, 0, 0))

   #put your code here

   pygame.display.flip()
pygame.quit()
```

3. Import particle emitter to main or wherever you're planning to use emitters<br><br>

## Particle emitter basic setup
To create a particle emitter you need to:
<t><div>
1. Import ParticleEmitter.<br>
<t>`from particles import ParticleEmitter`
2. Initialize the emitter **above the game loop**.<br>
<t>`myParticleEmitter = ParticleEmitter()`
3. Update the emitter **in the game loop**.<br>
<t>`myParticleEmitter.update(screen, delta)`
<t><t><sub>(delta is an optional setting that won't be required)</sub>
</div>

The emitter has default settings set up for all settings, so a basic falling particle system will display in the top left corner if you did this properly.<br><br>

