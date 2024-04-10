# Examples
The following examples will start easy and then get harder.<br>
All examples use a variety of particle settings in order to create the desired effect.<br>
Although not every particle setting was used within these 5 examples, most were used to the point that you should hopefully be able to figure out how to use the particle settings.<br>

# Easy

## spiderverseCircles
![](https://cdn.vox-cdn.com/thumbor/xYwUcnxBkvjIoBLQtDphcaIhzW8=/0x15:500x348/620x413/filters:focal(0x15:500x348):gifv():no_upscale()/cdn.vox-cdn.com/uploads/chorus_image/image/36992002/tumblr_lmwsamrrxT1qagx30.0.0.gif)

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

Now, what this code does isn't too complicated

_**Update Code:**_<br>
`spidercerseCircles.update(screen, delta, pos = pygame.mouse.get_pos())`


# Medium

## snow

## flashlight


# Hard

## transLight

## fireFade