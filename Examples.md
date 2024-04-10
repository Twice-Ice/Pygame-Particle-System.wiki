# Examples
The following examples will start easy and then get harder.<br>
All examples use a variety of particle settings in order to create the desired effect.<br>
Although not every particle setting was used within these 5 examples, most were used to the point that you should hopefully be able to figure out how to use the particle settings.<br>

# Easy

## spiderverseCircles

_**Init Code:**_<br>
`spiderverseCircles = ParticleEmitter(<br>
	updateAttributes = [<br>
		["randAdjustColor", [50, [(0, 0, 0), (255, 25, 255)]]],<br>
		["deleteOnVelo", [0, .25]],<br>
		["sizeOverVelo", [10, [0, 50]]],<br>
		["drag"],<br>
	],<br>
	initAttributes = [<br>
		["randColor"],<br>
		["randYVelo", 200],<br>
	]<br>
)<br>`

_**Update Code:**_<br>
`spidercerseCircles.update(screen, delta, pos = pygame.mouse.get_pos())<br>`


# Medium

## snow

## flashlight


# Hard

## transLight

## fireFade