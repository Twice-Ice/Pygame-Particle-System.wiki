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
Since there is only one init attribute, this becomes a lot easier to understand!

The only attribute that is applied at init is randVelo. This is applying xVelo and yVelo based on the following attribute settings. For xVelo, 75 is inputed, so a range of -75 to 75 will be applied to the x velocity of the particle. And very similarly with the yVelo. A range of -10 to 10 will be applied there.

### Update Attributes
Gravity! Each frame, .05 downwards velocity is applied to the particles. It is much less than the default .25 gravity though as to make the snow particles seem more floaty.

Next, there is randAdjustSize with a power of 2. This means that the size will be adjusted from a range of -2 to 2 and never go below or above the min or max size of the particles which is defined next with the [1, 4.5] ([min, max]).

Finally, randXVelo applies x velocity randomly from the range of -5 to 5.

### Update Code
`snow.update(screen, delta, pos = Vector2(SCREEN_SIZE[0]//2, -100))`

Now, with the update function it's very similar to the spiderverseCircles effect.

Inputing the screen that you want to draw on, and then delta to account for any lag.

The only thing that has changed is that now instead of pos being set to the mouse, pos is in the middle, 100 pixels above the screen. This allows for the particles to spread out from where the emitter is instead of all clumping up in one space.

## flashlight
_a gif of the particles should go here but that has to wait so this is the temp because sadj ;(_
![](https://github.com/Twice-Ice/Pygame-Particle-System/blob/main/gifs/pikachuSadj.gif)

### Init Code
```
flashlight = ParticleEmitter(
	updateAttributes = [
		["sizeOverDistance", [250, [10, 9, 0]]],
		["colorOverLife", [(255, 255, 150), (255, 255, 200), (200, 200, 150)]],
	],
	initAttributes = [
		["randAngle"],
		["moveOnAngle", 50],
	],
	maxParticles = 1000,
	particleLifetime = 250,
	ppf = 10,
)
```

### Emitter Settings
Most of the time, any and all emitter settings will be adjustments to allow for the particles to act in the intended way. Most adjustments will be to the three settings used in this example.

maxParticles, particleLifetime, and ppf being set as they are will most likely cause the emitter to stop emitting eventually as too many particles stay alive. This is intentional though as will be seen later in this example.

### Init Attributes
The Init attributes this time around are really quite simple. 

With randAngle, an angle is generated for each of the particles. 

Then, right after setting the angle, 50 velocity/speed is given in regards to the angle that was generated for each particle.

This allows for all of the particles to move out at a consistent speed.

### Update Attributes

Then, the update attributes get a little bit more complicated here.

To start, sizeOverDistance. This attribute controls the exact size of the particles over the distance. The maximum distance is set in the first setting and then all sizes are chosen in the following list. In this case, at a maximum distance of 250 (100%), 0 is the final size that the particles should have. However, at 0%, the particles will have a size of 10. Particle's scale is linearly based on the distance from the emitter.

Next, color over life. This is very similar to how the sizes were chosen for sizeOverDistance. The particle's color is linearly interpolated between all of the possible colors. At the start of the particle's life, it will have the color (255, 255, 150). At about halfway through it's life it will be somehwere between (255, 255, 200) and (200, 200, 150). At 90% of the way through it's life, it will have hit the final color; (200, 200, 150).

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