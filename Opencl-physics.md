The physics simulation is a working pool game---slightly simplified in order to reduce development time.  It deals primarily with rigid body physics and collisions in a 2D space.  Whereas the previous two case studies involve specialized code for solving specific problems, this case study was designed to show a more general case where a small section of a larger program is sped up using OpenCL and Kernel Fusion.

##Data Types
There are two major datatypes: the balls, the table and the cue.  Both take the *objects of arrays*  approach to performance and development.  As opposed to each ball being represented as an object, the container for all the balls is a single object.  The description of these data types is as follows:

* *Balls*  The Balls object contains the required data to hold an arbitrary number of pool balls.  In the case of standard eight ball, this is seven stripes, seven solids, the eight ball and the queue ball.  Each ball has a position, velocity, mass, radius and friction coefficient.   These are stored in a series of arrays which are mirrored on the target device.

* *Table* The Table contains the dimensions of the pool table as well the location and radius of each pocket.  These are also stored in arrays and mirrored on the target device.

* *Cue* The cue is just a set of two values: angle and power.  These are not kept in buffers on the target device, but are instead passed in as temporary constant values to each kernel.

##Operations
A working game requires a larger set of operations not related to OpenCL and these will not be discussed in detail.  Apart from the OpenCL execution of the game's physics, the game must handle and process input as well as render the game to the screen.  Because the game is 3D using OpenGL, the drawing functions cannot execute at the same time as the physics functions otherwise the game will lock up.  

In terms of OpenCL operations, the game must accomplish these tasks:
```
Hit the cue ball and impart momentum on it
Move the balls based on their velocities
Check to see if a ball has landed in a pocket
Handle collision detection with other balls
Handle collision detection with sides of table
Handle collision detection with pockets
```

These can be converted into a set of operations as shown here:  

* Impulse(balls, power, angle) -- Impart velocity to the cue ball based on the current cue angle and power
* moveBalls(balls) -- Move each ball based on velocity
* collideBalls(balls) -- Check for collisions with balls
* collidePockets(balls, table) -- check for collisions with the table pockets
* collideWalls(balls, table) -- check for collisions with the table Walls

Much like with linear algebra, it's worth considering synchronization.  Some operations, such as moving the balls require the result to be synchronized before further operations take place.  Likewise the impulse operations requires a synchronized input in order to properly start the balls in motion.

It is worth noting that while the collision functions could be combined into one, there are identifiable software engineering benefits to keeping them separate.  Primarily, I was concerned with testing each one in order to ensure they operated correctly.  This allowed for me to ensure the accuracy of the simulation.  Keeping them separate also allows for isolated development and prevents cascading changes.  Finally it allows for the ordering of the operations to change depending on requirements and the results of testing.

\subsection{Application: OpenCL Pool}
Unlike the other case studies which have several applications, OpenCL pool is much more focused and as such only has the one.  Nonetheless this provides evidence that KFusion is capable of improving the computational heart of a smaller application.  This subsection will detail the composition of the functions and other considerations.  The game itself can be seen in action at: http://youtu.be/idEr2-gtGTo

When actually developing the application it is important to order the operations correctly so they are amenable to fusion.  The correct ordering can be seen here:

This is because *moveBalls* requires synchronization after execution and the collision functions will work best if there is a synchronization just before all of them.  When applying fusion, it makes sense to ignore impulse as it is only executed once.  Fusing the contents of the while loop provides the best benefit.  The resulting fusion annotations can be seen in below

The simulation itself was designed to operate at a very small time-step of 0.1ms.  This was primarily done in the interest of accuracy, but also as a good judge of performance.  Also as a game-play feature, the player is allowed to see .2 second into the future when judging which shot to take.  This makes accomplishing a detailed simulation in a short period of time important.

OpenCL pool leverages OpenGL along with the GLUT toolkit to handle graphics and keyboard inputs and outputs.  The OpenCL code handles the games mechanics and is passed into GLUT in the form of a callback function.  This will be executed whenever the graphics and input systems are idle.  The fact that OpenCL is integrated in a larger application makes this case show how KFusion can improve OpenCL portion of an application which may have other functionality.

```
while(balls are moving):
	collideBalls(balls)
	collidePockets(balls, table)
	collideWalls(balls, table)
	moveBalls(balls)
```

```
#pragma startfuse
collideBalls(&g,timestep);	
collidePockets(&g);
collideWalls(&g);
moveBalls(&g,timestep);
#pragma endfuse		
```