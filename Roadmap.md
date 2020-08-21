Some preliminary notes about Fastscapelib goals and design.

## Feature parity with fastscapelib-fortran

This library is meant to eventually replace (drop-in) [fastscapelib-fortran](https://github.com/fastscape-lem/fastscapelib-fortran) as a dependency of [fastscape](https://github.com/fastscape-lem/fastscape). It is therefore important that all algorithms implemented in fastscapelib-fortran be also available here:

- flow routing
  - single and multiple directions flow routing
  - handle periodic boundary conditions
- closed depressions resolving
  - using basin-graph based method described in [Cordonnier et. al. 2019](https://esurf.copernicus.org/articles/7/549/2019/)
- linear diffusion
  - 2-d ADI scheme (no special treatment of boundaries)
  - spatially variable diffusivity coefficient
- channel erosion/transport by stream power law (SPL)
  - basic scheme, purely erosive
  - updated SPL with transport term described in [Yuan et. al. 2019a](https://doi.org/10.1029/2018JF004867)
  - spatially variable diffusivity coefficient
- marine transport/deposition described in [Yuan et. al. 2019b](https://doi.org/10.1016/j.epsl.2019.115728)
- 2-d horizontal rock advection
- 2-d flexure

## Flexible grids

Fastscapelib would have built-in support for various model grids:

- 1-d profile (e.g., for modelling hillslope cross-section or channel longitudinal profile)
- 2-d raster (uniform, rectangular grid)
- 2-d unstructured mesh

All grids would provide a common interface / abstraction for:

- setting/getting status at nodes (e.g., core, fixed-value, fixed-gradient, periodic, etc.)
  - useful so that model processes (tectonic, erosion, etc.) can properly handle domain boundary conditions following their needs/constraints
  - additionally, some grids may have specific methods for convenience (e.g., set top/bottom/left/right border status for 2-d raster grid) 
- very efficient iteration over grid node neighbors
  - follow periodic boundary conditions (if any)
  - additional options possible for some cases, e.g., raster-grid connectivity (i.e., 4 vs. 8 neighbors)
- iterating over grid nodes, skipping ghost nodes (nan value)
  - useful for the cases where one wants to model a domain with a complex shape (e.g., a single river catchment) using a simple grid (e.g., 2-d raster).

More grids (e.g., hex-grid) could be added later, or in third-party libraries.

See the implementation started in https://github.com/fastscape-lem/fastscapelib/pull/42  (WIP!)

## Flow graph

A graph of water and/or sediment flow connects flow donor node(s) to flow receiver node(s). This graph is acyclic and directed. It can be superimposed on any model grid.

Interface / abstraction for:

- building and/or updating based on an input terrain topography
- access to graph data (different structures)
  - adjacency matrix (sparse)
  - adjacency list (or fixed size donors/receivers arrays)
- get derived data
  - outlet/source nodes
  - river basin ids
  - sink/pit ids 
- graph traversal iterators
   - DFS or BFS
   - traverse the whole graph in upstream (outlet -> ridge nodes) or downstream (ridge nodes -> outlets) direction
     - we would benefit from a cached stack as this operation could be repeated many times in erosion solvers
   - from one given node in the upstream or downstream direction
- flow accumulation (i.e., accumulate any quantity given on grid nodes -- grid cell area, rainfall, runoff, sediment mass, etc. -- from upstream to downstream)

Flexible implementation:

- pluggable flow router (e.g., single vs. multiple flow directions, sparse-algebra vs explicit traversal)
- pluggable sink resolver (e.g., priority flood algorithm, basin-graph based method)
- sequential vs. parallel implementations (both have pro and cons, depending on use cases)

See https://github.com/fastscape-lem/fastscapelib/wiki/Design-notes:-flow-routing

## Basin graph

Mainly used for flow path enforcement with the method described in [Cordonnier et. al. 2019](https://esurf.copernicus.org/articles/7/549/2019/).

## Erosion / deposition processes

Those processes take some input topography, some parameters, a time step duration (+ other, optional fields) and update in-place the topography or return some erosion/deposition field (change in elevation).

Fastscapelib should provide a consistent API or framework for implementing it (either class-based or function-based).

Fastscapelib should also provide some internal abstraction layers for processes that reuse very similar numerical schemes (e.g., channel erosion/transport using the modified SPL and marine transport/deposition). This would make easier the addition of numerical scheme variant like the one proposed by [Hergarten, 2020](https://esurf.copernicus.org/preprints/esurf-2020-39/).

One given process may have multiple implementations:

- explicit vs implicit scheme
- a numerical scheme that is optimal for one kind of grid may not be optimal (or even applicable) to another grid (e.g., 2-d diffusion using ADI scheme cannnot be used on irregular grids)

Choosing one implementation over another could be implicit (given the grid) or explicit (selectors).

See https://github.com/fastscape-lem/fastscapelib/wiki/Design-notes:-erosion-processes (WIP!)

## Public API, bindings

- Idiomatic, full-featured C++ interface
- Idiomatic, advanced Python interface

Nice to have:

- Julia interface (landscape evolution modelling in Julia)
- C/Fortran interface (coupling with existing geodynamic models)
- Matlab? Reusing Fastscapelib in [Topotoolbox](https://topotoolbox.wordpress.com/)

## Test / Benchmark suite

Unit tests + benchmarks.
