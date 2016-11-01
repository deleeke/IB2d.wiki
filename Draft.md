How to Use VisIT:

1.  LagPtsConnect (Beams and springs)--> mesh

2.  LagPts (Vertex file: Channel and cylinder boundary) --> mesh
Lagrangian Points --> Mesh

3.  U* (U with x and y components gives the vector) --> Vector U

4. U* (Vector U) --> Pseudo color

==========================================================================================================================
Introduction

https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2728241/pdf/nihms-129523.pdf
https://arxiv.org/pdf/1610.07944v1.pdf

We created a second lagragian cylinder. It is represented by vertices connected by stiff springs and beams. It is tethered to the walls of the channel by damped springs. This allows for the osillation. 

Methods

We will be trying to model how a fluid flows through a cylinder in a channel.  To model such a cylinder that can react to the environment, we will be using the concept of springs within our model in the capacity of beams, damp springs, etc.  

But before we define the structures within our model, we have to clearly define the space we will be working with and discretize it (as we have done for the heat equation and random walks, etc).  Take a look in our "VIV_Cylinder_Geometry" file.  First, we begin by breaking up our domain space by defining our Lx and Ly, which represent the length of our domain space that has been "scaled down" to 1.  Of this entire domain space, we can define some Nx, Ny, which break up our domain into a 128 by 128 grid.  Lx/Nx then represents the length of the equally divided x domain over our Nx (128) spaces, or dx.  While this is a pretty fine discretization of our space, we are actually creating an even finer space by defining ds=1/2*dx.  This finer mesh ensures that no fluid will "leak through".  Another way to think about this is that each fluid grid has two structure points.      

After defining our space, we can discuss how the different structures are constructed within our model.  A few files have been created that have been called by functions that all other functions from other "Black Box" type codes (all we know is that it makes things work!).  

1. .vertex: These are our stationary/static points that represent all the possible Lagrangian/boundary points (the points of the cylinder, channel, etc) that we can work with within our domain.  The file itself tells us how many vertex points exist (1194, line 1) and the columns tell us the x and y coordinates respectively.  For instance, line 2 gives (x=4.9999999999, y=4.000000000002) as our coordinate points of our first vertex point.  Each point is also given a certain ID number (1 to 1194). 

2. .target: After we have defined our entire domain space of stationary points, we can define which points are our stationary target points, or points of the channel wall.  We have our 968 channel points, each with its own "ID number."  Then, we are given a column of "spring stiffness" points.  This is given to describe how our points are "precisely rigid" in that as fluid flows through the channel, there is some movement away from the initial stationary point, but because they are tethered together, it will always move back to that point.

3. .spring: Now that we have defined all of our possible boundary points and the channel points, we can define the relationships between these points that create our model (where the springs are, etc).  Springs, in our model, will connect each of the points in our cylinder AS WELL as points across from our cylinder to maintain a stiff, rigid circlular shape for our cylinder.  In our spring file, we note that there are 339 springs.  The next two columns represent the "ID points" that were first defined in our .vertex file that are connected by a spring.  The third column is our spring's stiffness (In physics, defined by "k" from F=-kx, but in our input file it is 2E7) and the last column is the resting length of our spring.  Again, this goes back to why we are using springs in the first place.  Springs have the characteristic that they oscillate back and forth, but there is a certain position that they want to always return to, which is what the resting length is representative of (F=-k(x-xrl)).  

4.  .beam: Up until now, we have defined our cylinder as connected springs that help maintain the rough circular shape of a cylinder that undergoes forces of fluid flowing past it.  Yet, there is still a tendency for this circular shape to morph and transform more than it ought to.  To reinforce it's shape further, we establish beams, which connect three points of our cylinder's vertexes that define a certain prescribed angle for our points.  Similar to the set up of our other .___files, we are given 226 beam springs which connect three different points from our vertex with a set stiffness, k and a "preferred curvature" that takes the place of our resting length in previous files.

5.  .dspring:  Lastly, we have a damp spring, which is tethered from some point on our cylinder to a point on the channel wall to keep our cylinder in place.  The file itself, once again, tells us there are two such springs.  The first spring connects ID 969 to 620 (presumably one is the tether point and the other represents the point in our channel wall represented by column 1 and 2).  We are also given the stiffness, k (2.E4), our resting length (6.666E-2), and our damping force (5).      
**Also note that we need to have superior book keeping so that we don't lose sight of which points are our points on the circle, and which points are on our channel (e.g. How do we really know that the id numbers of 944 and 23 are referring to two points in our circle and not just some random channel point).

Manipulations

Now that we are familiar with all of the columns within our file, we can change a few things within our geometry to see what happens in our simulation.

After we have created two cylinders, we can create four different situations:

1. [elijah]"Double Regular":Two cylinders with normal radius (r/6) same distance, d apart 

2. [jessica]"Small Double":Two cylinders with smaller radius (r/8) with same distance, d apart

3. [maria]"Wide Spaced Regular": Two cylinders with normal radius (r/6), with bigger distance apart, 2*d apart
--> Change x1_0=0.3 to 0.1

4. [molly]"Fixed Double":Two fixed cylinders (Don't read in damped spring info from input file and copy "Channel Flow" file)

For each of our situations, we can:

1. High viscosity (Lower Reynold's Number): change mu from .001 to .01

2. Low viscosity- (Higher Reynold's Number): change mu from .001 to .0001 

3. Modify stiffness of damp spring (k=2e6) with a normal velocity (mu=.001)


Conclude