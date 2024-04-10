# Examples
The following examples will start easy and then get harder.<br>
All examples use a variety of particle settings in order to create the desired effect.<br>
Although not every particle setting was used within these 5 examples, most were used to the point that you should hopefully be able to figure out how to use the particle settings.<br>

# Easy

## spiderverseCircles
_a gif of the particles should go here but that has to wait so this is the temp because sadj ;(_
![](https://github.com/Twice-Ice/Pygame-Particle-System/blob/main/gifs/pikachuSadj.gif)

_**Init Code:**_<br>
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

_**Update Code:**_<br>
`spidercerseCircles.update(screen, delta, pos = pygame.mouse.get_pos())`

Here we have the update code. It's far simpler, and that's as it should be.
We pass the screen which we want to draw on, and then delta if we have deltatime in our game/application, and finally the pos at which we would like to spawn the particles. It doesn't get simpler than that!
If delta wasn't set then the system would just assume that delta = 1.


# Medium

## snow
_a gif of the particles should go here but that has to wait so this is the temp because sadj ;(_
![](https://github.com/Twice-Ice/Pygame-Particle-System/blob/main/gifs/pikachuSadj.gif)

_**Init Code:**_<br>
```

```

### Init Attributes

### Update Attributes

_**Update Code:**_<br>
``

## flashlight
_a gif of the particles should go here but that has to wait so this is the temp because sadj ;(_
![](https://github.com/Twice-Ice/Pygame-Particle-System/blob/main/gifs/pikachuSadj.gif)

_**Init Code:**_<br>
```

```

### Init Attributes

### Update Attributes

_**Update Code:**_<br>
``

# Hard

## transLight
_a gif of the particles should go here but that has to wait so this is the temp because sadj ;(_
![](https://github.com/Twice-Ice/Pygame-Particle-System/blob/main/gifs/pikachuSadj.gif)

_**Init Code:**_<br>
```

```

### Init Attributes

### Update Attributes

_**Update Code:**_<br>
``

## fireFade
_a gif of the particles should go here but that has to wait so this is the temp because sadj ;(_
![](https://github.com/Twice-Ice/Pygame-Particle-System/blob/main/gifs/pikachuSadj.gif)

_**Init Code:**_<br>
```

```

### Init Attributes

### Update Attributes

_**Update Code:**_<br>
``