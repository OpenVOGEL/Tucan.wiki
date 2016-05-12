The structure of VOGEL is split in two main parts: the calculation model, and the visual model. Keeping this structure is a general good practice in the development of software. Although the size of VOGEL is relatively small compared with other applications, this structured way of programming is very important for maintaining the code and expanding the capabilities. A good application always begins with a solid basic structure.

The visual models and the calculation models have several things in common, but they are essentially different. While the calculation model only holds data and methods that are relevant for running the simulation, the visual model processes the user input data, and recreates with it the model that the CC needs and the model the user wants to see and interact with. Just as an example, the calculation core doesn’t need to know about which color you are representing a surface, or about how the surface has been created. It only expects to receive elements which are part of that surface.
The visual models and the calculation models store and manage their own data apart and in the most convenient way for the task they have been assigned. By doing that, they are more efficient in their job.

Visual models can be of two types: a design model or a post-process model. The former is responsible of building up the model from raw data, while the last one is a static representation of the calculation model after the simulation.
All models in VOGEL are written in the AeroTools dynamic library.
## The design model
The purpose of the design model is to transform the user input data into a general concept that can be represented visually and that can be translated into a calculation model. The user interacts with the design model by changing the input data until he is satisfied and decides to run the simulation. The design model is therefore home of the raw input data, the meshing algorithms and the visualization properties.
The raw input data is all that information that defines the geometry and properties of the object. For a wing this might be for instance its wingspan, for a fuselage the detailed definition of the cross sections, and for an engine nacelle its diameter. This raw data is then taken by the mesher, an algorithm that knows what these fields mean and is able of bringing them all together to generate a set of nodes and interconnected panels that represent the geometry of the object.
As in a LEGO toy, VOGEL splits the design model in basic bricks that can be connected or simply put together. The current version supports the next basic bricks:
•	Lifting surfaces
•	Fuselages
•	Jet engine nacelles
Other models can be added to expand the capability of the software too. You could, for instance, add a model of a car, and embedded turboprop nacelle in a wing, or a wind turbine mast.
The only limitation of these bricks is that they can only be made of triangular or quadrilateral panels, and they can only fit in one of two categories, slender or massive. Massive objects always have to be closed, while slender objects always have to be open. A slender object could be regarded as a paper sheet, while massive objects could be regarded as thick solid body.
Slender objects in VOGEL are allowed to shed vorticity and deform. This means that their visual model not only contains geometric information, but also information about its structure and aerodynamic properties.
All bricks in VOGEL are inherited from the BasicSurface class, which provides basic functionalities: a general definition of the mesh and visualization properties.
