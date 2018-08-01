The following features are planned for the firsts two releases of fastscapelib:

- add hillslope erosion by linear diffusion (support both spatially constant and variable coefficient)
- create a `FlowGraph` class for all flow-related things (e.g., compute flow receivers/donors, flow graph traversal, accumulation of quantities along flow paths, sink resolving, etc.)
- create a `BasinGraph` class (used for sink resolving and maybe more)
- add support for different boundary conditions
- add wrappers for some functions of the richdem library

The features below will probably be added later:

- add Fortran bindings
- add helper functions for generating initial topographies
- add support for multiple flow directions
- add options for dealing with erosion under the water level
- add flexure
