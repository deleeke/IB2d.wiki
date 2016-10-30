We will be trying to model how a fluid flows through a cylinder in a channel.  To model such a cylinder that can react to the environment, we will be using the concept of springs within our model in the capacity of beams, damp springs, etc.  

But before we define the structures within our model, we have to clearly define the space we will be working with and discretize it (as we have done for the heat equation and random walks, etc).  Take a look in our "VIV_Cylinder_Geometry" file.  First, we begin by breaking up our domain space by defining our Lx and Ly, which represent the length of our domain space that has been "scaled down" to 1.  Of this entire domain space, we can define some Nx, Ny, which break up our domain into a 128 by 128 grid.  Lx/Nx then represents the length of the equally divided x domain over our Nx (128) spaces, or dx.  While this is a pretty fine discretization of our space, we are actually creating an even finer space by defining ds=1/2*dx.  This finer mesh ensures that no fluid will "leak through".  

After defining our space, we can discuss how the different structures are constructed within our model. 

Another way to think about this is that each fluid grid has two structure points.    

  

Intro here

We created a second lagragian cylinder. It is represented by vertices connected by stiff springs and beams. It is tethered to the walls of the channel by damped springs. This allows for the osillation. 

Own parts
(each do a scenario and write about it)
* Two identical cylinders
* Two identical cyliders, one with stiffer tethers
* Two identical cylinders with differnent viscosity than original
* Two smaller cylinders

Add paper stuff
* compare to the literature

Conclude