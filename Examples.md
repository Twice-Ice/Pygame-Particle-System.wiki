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
Since 

_**Update Code:**_<br>
`spidercerseCircles.update(screen, delta, pos = pygame.mouse.get_pos())`


# Medium

## snow

## flashlight


# Hard

## transLight

## fireFade