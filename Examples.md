# Intro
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
`flashlight.update(screen, delta, pos = pygame.mouse.get_pos())`

The update code is real basic, only setting the position of the emitter to the mouse.
Something interesting about this though is that since the size of the particles is based on the distance from the emitter (in this case, the mouse), the particle's are only visible if they are close to the mouse. Henceforth, the flashlight-like effect.

# Hard

## transLight
_a gif of the particles should go here but that has to wait so this is the temp because sadj ;(_
![](https://github.com/Twice-Ice/Pygame-Particle-System/blob/main/gifs/pikachuSadj.gif)

### Init Code
```
transLight = ParticleEmitter(
	updateAttributes = [
		["colorOverDistance", [250, [
			(91, 206, 250),
			(91, 206, 250),
			(0, 0, 0),
			(245, 169, 184),
			(245, 169, 184),
			(0, 0, 0),
			(255, 255, 255),
			(255, 255, 255),
			(0, 0, 0),
			(245, 169, 184),
			(245, 169, 184),
			(0, 0, 0),
			(91, 206, 250),
			(91, 206, 250),
			(12, 12, 12)
		]]],
		["sizeOverLife", [2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 0]],
		["deleteOnSize", [0, 1]],
	],
	initAttributes = [
		["randAngle"],
		["moveOnAngle", 20]
	],
	particleLifetime = 250,
	maxParticles = 1000,
	ppf = 10,
)
```

### Emitter Settings
Like the flashlight example, the particle system has very basic emitter settings.
The particleLifetime, maxParticles, and ppf all allow for the particles to stick around for a bit without being a hindrance on performance. (for the most part lol)

### Init Attributes
Again, exactly like the flashlight example;
randAngle is used to set a random angle for each particle,
and moveOnAngle moves each particle at (in this case) 20 speed on that angle.

*Note: it is very important that randAngle is called before moveOnAngle as if the particles are given velocity before their angle is set, they will all have the default angle of 0.*

### Update Attributes
Now the update attributes are why this is a hard example.

To start, colorOverDistance. There's a couple patterns to notice. The colors make up the trans flag, and the maximum distance is at 250. Instead of thinking of 250 as the maximum distance at which the final color is reached, instead it should be interpreted as the length of the flag in all directions from the emitter's position.

While the colors themselves don't entirely matter, it's important to note that there is (0, 0, 0) (black) in between each color. This is to prevent a messy blending of the colors which makes them much harder to distinguish form eachother.

Another trick used is doubling up on the colors from within the list. We don't want black to be the dominant color, so making each "bar" of the flag be defined as 2 parts color, 1 part dividing color, then we will have those divisions of color without reducing the impact of the chosen colors.

Finally, the last color in the list (12, 12, 12) is slightly brighter than just pure black so that it can be seen on it's background. This makes for moving around the mouse to be a little more intuitive than just guesswork at where all of the living particles are.


Next, sizeOverLife. This uses very similar tricks to those used in colorOverDistance.

Since there is a linear division between the sizes regardless of how important they are, an effect is achieved where only at the very end of the particle's life will it size down to 0 and disappear. 

This is done by stacking up the size 2 many many times. You could think of it as 93% of the particle's life will be with the size of 2 and then at the very end after 93% the particle will rapidly shrink into oblivion.


Now the final update attribute, deleteOnSize.

It does as it describes and will delete a particle once it reaches a size. The first number, 0, is the size at which the particle should be deleted. However, due to some semi-complicated math, an exact value of 0 shouldn't be the only size value at which the particle can be deleted.

This is why there is the 2nd value. The minimum distance. This variable controls how far away a size has to be before the particle is deleted. in this case, it's 1. So the effective range of possible sizes before the particle is deleted range is [-1, 1].

*I do recognize that this final attribute is essentially useless in this case, but I wanted to show real world syntax for how most of these attributes were implemented.*

### Update Code
`transLight.update(screen, delta, pos = pygame.mouse.get_pos(), velo = -Vector2(pygame.mouse.get_rel())/7.5)`

This update code is a pretty simple setup as most of the bulk work is done from within the emitter's init call.
This code just has the emitter set to the mouse's position, and takes it's velocity. The velocity is then reduced so that particles don't fly everywhere, but this can be adjusted by changing the 7.5 to something else.

## fireFade
_a gif of the particles should go here but that has to wait so this is the temp because sadj ;(_
![](https://github.com/Twice-Ice/Pygame-Particle-System/blob/main/gifs/pikachuSadj.gif)

### Init Code
```
fireFade = ParticleEmitter(
	pos = Vector2(SCREEN_SIZE)//2,
	updateAttributes = [
		["dragOverLife", [.15, .2, .2, .2, .5, 1, 5]],
		["sizeOverVelo", [6.5, [5, 6, 7, 8, 9, 9]]],
		["gravity", .02],
		["randVelo", 2.5],
		["deleteOnColor", [(0, 0, 0), 15]],
		["colorOverVelo", [6.5, [(0, 0, 0), (50, 10, 100), (255, 75, 20), (255, 100, 50), (255, 125, 50), (255, 200, 75)]]],
	],
	initAttributes = [
		["randAngle"],
		["moveOnAngle", 20],
		["randVelo", 15]
	],
	maxVelo = 15,
	maxVeloAdjust = 5,
	maxParticles = 1000,
	particleLifetime = 1000,
	ppf = 7.5,
	spawnType = "onMove",
	ppfMaxVelo = 2.5,
)
```

### Emitter Settings
This is by far the most difficult emitter with many many settings.

To start, we set the maxVelo as to avoid particles going so fast that they fly off of the screen being impossible to view before they die moments later.

However, since maxVelo sets all of the particles to a consistent speed once they surpass that speed, a maxVeloAdjust is applied. This changes the range of maximum speeds that the particles can hit from just being 15 speed, all the way to [10, 20] (15-5, 15+5). This prevents clumping and provides a nicer overall look to the particles.

Next, the most common settings: maxParticles, particleLifetime, and ppf. These can all be adjusted to create a better desired effect with particle density.

Finally, spawnType and ppfMaxVelo. These settings allow for further configuration of how many particles spawn based on the velocity of the emitter.
In this case, spawnType is set to "onMove" instead of "Default" in order to make sure the particles aren't all spawning at the maximum ppf every frame. And further more, because ppfMaxVelo is set to 2.5, particles won't spawn in when the mouse isn't moving. 
*Note: if velo isn't set, then spawnOnMove and ppfMaxVelo become useless.*

### Init Attributes
The init attributes are probably the most basic part of this emitter.

Just like with the flashlight, and transLight emitters, a random angle is chosen with randAngle, and then the particles are given 20 speed/velocity in those directions with moveOnAngle.

After that to provide a little more random shifting around, randVelo is applied. This gives random x velocity with the range [-15, 15] and some random y velocity with the same range of [-15, 15].

### Update Attributes
Now, this is the most complicated part of the entire system. 

To start, dragOverLife. In this case, dragOverLife is used to make sure that the particles stop fully upon their life ending.
There is a couple tricks used similar to earlier examples where .2 is used multiple times in a row to allow for .2 to be used as the drag in more of the particle's life.

sizeOverVelo makes sure that the size is based on the velocity of the particle. The maxVelo at which the particles would have their final size is at 6.5 velo. By default, the velocity is determined as the average of x and y velos. The size is linearly scaled between all of the options depending on what the velocity is determined to be as a percentage over 6.5/the maxVelo.

Next, gravity. A lot of the options used in complicated systems such as this one are just to provide a little change to the overall system. Most of the time, gravity wouldn't play a big impact in the system. However without gravity, the fire just wouldn't look right.

randVelo here is used to prove a little bit of that flicker that you may see in fire. Fire in real life sort of shifts around and looks a little crazy. In order to simulate this, each frame a little bit of random velocity is applied to the x and y velocities of the particles.

Now, deleteOnColor. While that would be the next attribute to go over, I am going to wait until after going over the next attribute; colorOverVelo.
colorOverVelo will set the colors differently based on how fast the particles are going. With a maxVelo of 6.5, the particles will shirt between all of the colors depending on how fast they were going. A lot of these changes in color are slight but they provide a lot of insight for how the particles should look. Since there is the same amount of colors as there were sizes in sizeOverVelo, as well as using the same maxVelo of 6.5, these two systems are lined up for the particles. These attributes make the particles look like they are bigger and brighter when moving fast while also being smaller and duller when moving slowly.

Now finally, deleteOnColor. Because the colors used in colorOverVelo are so... well, colorful, this isn't called too often. When it is called, it's called when the particles have near 0 velocity and are very close to (0, 0, 0) as their color. This all makes sense, however, the minDistance value of 15 may seem a bit high. When considering that in colors, you're taking the average distance of 3 different channels of color which each have a maximum color value of 255. This makes 15 seem relatively small by comparison now because you're only accounting for 5% (15/255) of the total color range.

### Update Code
`fireFade.update(screen, delta, pos = pygame.mouse.get_pos(), velo = -Vector2(pygame.mouse.get_rel())/7.5)`

Now again, this is very similar to a few of the other examples. It's a great way to take the mouse's velocity and position without overwhelming the system with too much speed. The reason why the mouse velocity is negative is so that the particles go in the same direction as the mouse is headed instead of away. It's also reduced to velo/7.5 as to avoid too much speed being given to the particles.