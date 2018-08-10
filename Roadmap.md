The following features are planned for the firsts two releases of fastscapelib:

- add hillslope erosion by linear diffusion (support both spatially constant and variable coefficient)
- support spatially variable stream-power-law coefficient
- create a `FlowGraph` class for all flow-related things (e.g., compute flow receivers/donors, flow graph traversal, accumulation of quantities along flow paths, sink resolving, etc.)
- create a `BasinGraph` class (used for sink resolving and maybe more)
- add support for different boundary conditions (maybe in its own class: structure with categorical arrays / one-hot encoding + helper functions)
- add wrappers for some functions of the richdem library
- setup windows CI (appveyor)

The features below will probably be added later:

- enhance documentation (add section on algorithm description and illustration)
- add Fortran bindings (which probably means adding a C interface as well, see some refs [here](https://github.com/constantinpape/z5/issues/68))
- add helper functions for generating initial topographies
- add support for multiple flow directions
- add options for dealing with erosion under the water level
- add flexure
- add sediment transport and deposition
- maybe speed-up some algorithms using SIMD instructions (maybe [xsimd](https://github.com/QuantStack/xsimd) would be useful here)
- add wrappers for some features of [LSDTopotools](https://github.com/LSDtopotools/LSDTT_public)
- Improving Python package building (using [scikit-build](https://github.com/scikit-build/scikit-build))?
- parallel/distributed friendly way of flow tree traversal (like in [quagmire](https://github.com/University-of-Melbourne-Geodynamics/quagmire))
- Add non-local transport (fractional diffusion): see [Tadjeran and Meerschaert, 2007](https://www.stt.msu.edu/users/mcubed/ADICN.pdf)
- Add MATLAB bindings (ask Wolfgang)
