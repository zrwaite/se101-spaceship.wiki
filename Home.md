# Welcome to the SpaceshipJavascript wiki!

## Most of our project planning will happen here. 

## Tasks! Find your todo list [here](https://github.com/zrwaite/SpaceshipJavascript/wiki/Tasks)

Find the live game [here](https://zrwaite.github.io/SpaceshipJavascript/)

Find file translation information [here](https://github.com/zrwaite/SpaceshipJavascript/wiki/File-Translation)

## Big Design Decisions

### Multiple Spaceships:
* Every spaceship starts at the same point
* No collision between spaceships

### Multiple Galaxies: 
* Only render one galaxy/solar system at a time
* Wait for either all ships to go through warp gate, or user to click "Move to next"

### Concurrency? 
* We aren't going to use concurrency for now, a simple game loop should work
	* Unless explicit extra threads created, improvements might be minimal due to likely non-blocking calls
* Call update function, then call game function
	* Can wrap Spaceship update functions in Promises to resolve at same time
		* Reject promise if timeout is exceeded (ensures refresh rate can be maintained)
		* Resolved promised indicates successful update
* Throttled for 60Hz

### Libraries:
* If a library is needed, try to keep it small
* Using libraries that are maintained & tested are ideal
* For example, the library we are using for vector calculations is only about 100 lines of javascript
* [List of Classes/Methods that we need implementations for](https://docs.google.com/document/d/1mfE7YpkCh2F89YwdOgCaoTlIFWHrZ09tiCPC6n7ehuk/edit?usp=sharing)

### Game engine:
* We are not going to use a game engine, we will use html canvas and organize the files ourselves. 
* Canvas will have camera toggle options:
	1. Solar system view: zoomed out, single page
	2. Ship view: zoomed in, moving background

### Physics engine:
If we decide that a physics engine is needed for more game speed, we will look further into matter.js
