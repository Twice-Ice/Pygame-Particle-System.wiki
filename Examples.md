# Examples
The following examples will start easy and then get harder.<br>
All examples use a variety of particle settings in order to create the desired effect.<br>
Although not every particle setting was used within these 5 examples, most were used to the point that you should hopefully be able to figure out how to use the particle settings.<br>

# Easy

## spiderverseCircles
_a gif of the particles should go here but that has to wait so this is the temp because sadj ;(_
![](https://github.com/Twice-Ice/Pygame-Particle-System/blob/main/gifs/pikachuSadj.gif)

### Init Code
```
spiderverseCircles = ParticleEmitter(
	updateAttributes = [
		["randAdjustColor", [50, [(0, 0, 0), (255, 25, 255)]]],
		["deleteOnVelo", [0, .25]],
		["sizeOverVelo", [10, [0, 50]]],
		["drag"],
	],
	initAttributes = [
		["randColor"],
		["randYVelo", 200],
	]
)
```

Now, what this code does isn't too complicated and assuming that you've taken a quick glance at the particle settings it should be a breeze.

### Init Attributes

This includes randColor with just the default settings. If we go into the the wiki, we'll know that the default settings for randColor are: (255, 255, 255). randColor defaults some other settings such as setting the randType (how the color is handled) as "color" mode.
This all means that at init, the particle will have a random color from within the range of (0, 0, 0) to (255, 255, 255).

We also have randYVelo with a very high 200 pixels range. Which will assign the particles a range of -200 to 200 for it's y velocity.

### Update Attributes

Continuing the trend of color, we have randAdjustColor. The first setting, pow is the maximum value that we can possibly adjust the color by. Next, the min and max colors. These are where the purple/pink colors for this emitter come from.

Then we have deleteOnVelo which does as described, it deletes the particles if their velo gets to a the first setting, 0. The second setting is how close the velocity has to be to 0 (the first setting) before it is deleted. Without getting too technical, this is used to avoid cases where the particle isn't deleted.

Next, we have sizeOverVelo which will change the particle's size depending on what the velocity of the particle is. The first value, 10, is the velocity in which the particle is at 100% of it's size. This means that from the min size and max size list ([0, 50]) we would be at size = 50. 

Finally, drag using default settings. Again, from the wiki, we know that the settings are [.15. .2]. The first value is the amount of drag which we want to apply to the particles each frame. Then, the .2 is the minimum value before the particle's velocity will be set to 0. This is in place for the same reason as deleteOnVelo has a second setting.

### Update Code
`spidercerseCircles.update(screen, delta, pos = pygame.mouse.get_pos())`

Here we have the update code. It's far simpler, and that's as it should be.
We pass the screen which we want to draw on, and then delta if we have deltatime in our game/application, and finally the pos at which we would like to spawn the particles. It doesn't get simpler than that!
If delta wasn't set then the system would just assume that delta = 1.


# Medium

## snow
_a gif of the particles should go here but that has to wait so this is the temp because sadj ;(_
![](https://github.com/Twice-Ice/Pygame-Particle-System/blob/main/gifs/pikachuSadj.gif)

### Init Code
```
snow = ParticleEmitter(
	updateAttributes = [
		["gravity", .05],
		["randAdjustSize", [2, [1, 4.5]]],
		["randXVelo", 5]
	],
	initAttributes = [
		["randVelo", [75, 10]]
	],
	particleLifetime = 500,
	maxParticles = 1000,
	ppf = 5,
	cull = [False, True, True, True],
)
```

### Emitter Settings
Here we get a bit more complicated, so we have a few settings that are applied to the particle emitter to help achieve the desired effect; _SNOW_!

The first attribute used is particleLifetime to make sure that particles last long enough to be deleted off screen.

Then, maxParticles to make sure we don't ever hit the limit for how many particles there can be on screen.

ppf, particles per frame, being much higher than typical allows for a specific amount of snowfall to be set and controlled.

And finally the most complicated part, cull. Instead of a boolean, it is now a list of booleans. The syntax for the list goes [top, bottom, left, right] to ensure culling on specific sides of the screen. This will become important later when looking at the update attributes. Since only top is set to False, particles can exist above the screen and on screen, but nowhere else and will be removed.

*The culling is specifically set to avoid cases where the particles don't die off and then the system hit's it's maximum particles number before the desired effect is achieved.*

### Init Attributes

### Update Attributes


### Update Code
``

## flashlight
_a gif of the particles should go here but that has to wait so this is the temp because sadj ;(_
![](https://github.com/Twice-Ice/Pygame-Particle-System/blob/main/gifs/pikachuSadj.gif)

### Init Code
```

```

### Init Attributes

### Update Attributes

### Update Code
``

# Hard

## transLight
_a gif of the particles should go here but that has to wait so this is the temp because sadj ;(_
![](https://github.com/Twice-Ice/Pygame-Particle-System/blob/main/gifs/pikachuSadj.gif)

### Init Code
```

```

### Init Attributes

### Update Attributes

### Update Code
``

## fireFade
_a gif of the particles should go here but that has to wait so this is the temp because sadj ;(_
![](https://github.com/Twice-Ice/Pygame-Particle-System/blob/main/gifs/pikachuSadj.gif)

### Init Code
```

```

### Init Attributes

### Update Attributes

### Update Code
``