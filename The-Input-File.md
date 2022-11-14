
### Input File Format
`AthenaK` requires an input file containing runtime parameters. Usually this file is given the name `<problem-name>.athinput`, where `<problem-name>` is an identifier of the problem. Sample input files are provided in `inputs/`.

Within the input file, parameters are grouped into named blocks, with the name of each block appearing on a single line within angle brackets, for example
```
    <time>
    cfl_number = 0.4       # The Courant, Friedrichs, & Lewy (CFL) Number
    nlim       = -1        # cycle limit
    tlim       = 1.0       # time limit
```
Block names must always appear in angle brackets on a separate line (blank lines above and below the block names are not required, but can be used for clarity).

Below each block name is a list of parameters, with syntax
```
    parameter = value [# comments]
```
White space after the parameter name, after the `=`, and before the `#` character is ignored. Everything after (and including) the `#` character is also ignored. Only one parameter value can appear per line. Comment lines (i.e. lines beginning with `#`) are allowed for documentation purposes. Both block names and parameter names are case sensitive. Note that tab should not be used in the input file as the parser does not support it.

### List of Input Blocks and Parameters
* `<comment>` (optional) : for documentation purposes
  * `problem` (optional) : problem description
  * `reference` (optional) : journal reference (if any)
  * `configure` (optional) : suggested configuration parameters
* `<job>` (**mandatory**)
  * `problem_id` (**mandatory**) : used in the output file names
* `<output[n]>` (optional) : output information (`[n]` is an integer)
  * `file_type` (**mandatory**) : file type (`vtk`, `bin`, `rst`, etc.; see [[Outputs]])
  * `dt` (dt or dcycle is **mandatory**) : output interval in computing time
  * `dcycle` (dt or dcycle is **mandatory**) : output interval in cycles
  * `variable` (depends) : variable(s) to be output (see [[Outputs]])
  * `data_format` (optional; used only for `.tab` and `.hst`) : format specifier string used for writing data (e.g. `%12.5e`)
  * `id` (optional) : output ID used in file names (default = `out[n]`)
  * `slice_x?` (optional) :  sliced output in orthogonal directions at the specified position (`? = 1, 2, or 3`)
  * `ghost_zones` (optional) : include boundary ghost cells in output (default = `false`)
* `<time>` (**mandatory**) : the CFL number and limit of the simulation
  * `cfl_number` (**mandatory**) : the Courant, Friedrichs, & Lewy (CFL) Number
  * `nlim` (**mandatory**) : time step limit (-1 = infinity)
  * `tlim` (**mandatory**) : time limit in computing time
  * `start_time` (optional) : time at the beginning of new simulation (default = 0)
  * `integrator` (optional) : time-integration scheme. Choices:
    * `rk2` (*default*) : second-order accurate Runge-Kutta/Heun's method
    * `rk3` : third-order accurate Strong Stability Preserving (SSP) variant
* `<mesh>` (**mandatory**) : grid configuration
  * `nx1,nx2,nx3` (**mandatory**) : the number of cells in the x1, x2, x3 directions, respectively (`nx3=1` means 2D, `nx2=1` implies 1D)
  * `x1min,x1max`, etc. (**mandatory**) : positions of the minimum and maximum surfaces (i.e., the box size)
  * `ix1_bc,ox1_bc`, etc. (**mandatory**) : boundary conditions (see [[Boundary Conditions]])
  * `refinement` (optional) : enabling adaptive mesh refinement (default = none, see [[Adaptive Mesh Refinement]])
  * `numlevel` (optional) : the number of AMR refinement levels (default = 1, see [[Adaptive Mesh Refinement]])
  * `derefine_count` (optional) : the number of timesteps required before derefinement (default = 1, see [[Adaptive Mesh Refinement]])
* `<meshblock>` (optional) : domain decomposition unit (see [[Using MPI and OpenMP]])
  * `nx1,nx2,nx3` (mandatory) : the number of the cells per MeshBlock (decomposition unit) in x1, x2, x3, respectively
* `<refinement[n]>` (optional) : (static) refinement regions (`[n]` is an integer, see [[Static Mesh Refinement]])
  * `x1min,x1max,` etc. (mandatory) : positions of the refined regions
  * `level` (mandatory) : refinement level (root level = 0)
* `<loadbalancing>` (optional) : parameters for load balancing (see [[Load Balancing]])
  * `balancer` (optional) : load balancing method (default/manual/automatic)
  * `interval` (optional) : interval between load balancing (default = 10)
  * `tolerance` (optional) : acceptable load imbalance (default = 0.5 = 50%)

* `<hydro>` (**mandatory**) : parameters of hydrodynamics
  * `iso_sound_speed` (**mandatory** for isothermal EOS) : sounds speed in the isothermal EOS
  * `gamma` (**mandatory** for adiabatic EOS) : adiabatic index
  * `active` (optional) : `true`= dynamically evolve the fluid, `background`= the fluid is defined but the hydrodynamic variables are constant in time, `false` (under construction) = no hydrodynamic variables are defined across the domain (default = `true`)
  * `dfloor`, `pfloor`, `sfloor` (optional) : density, pressure, and passive scalar concentration floors
  * `gamma_max` (optional) : maximum Lorentz factor in SR and GR (default = 1000)
  * `rho_min, rho_pow, u_min, u_pow` (optional) : additional controls for density and internal energy floors used in GR
  * `rho_pmag_min`, `u_pmag_min` (optional) : limits on plasma sigma and beta used in MHD in SR and GR
* `<turbulence>` (optional) : parameters for turbulence driver (see [[Turbulence Driver]])
  * `dedt` (mandatory) : energy injection rate (for driven) or total energy (for decaying)
  * `nlow` (optional) : cut-off wavenumber at low-k
  * `nhigh` (optional) : cut-off wavenumber at high-k
  * `expo` (optional) : power-law exponent of the power spectrum (P_v ~ k^{-expo})
  * `tcorr` (mandatory for `turb_flag>1`) : correlation time for the OU process (both impulsive and continuous)
  * `dtdrive` (mandatory for `turb_flag=2`) : time interval between perturbation (impulsive)
  * `f_shear` (optional) : the ratio of the shear component
  * `rseed` (optional) : seed for the random number. If negative, the seed will be automatically set (not reproducible). If non-negative, the seed will be set by hand (not recommended for `turb_flag=3`)
* `<orbital_advection>` (optional) : parameters for orbital advection (see [[Orbital Advection]]), shearing box (see [[Shearing Box]]), and rotating system (see [[Rotating System]])
  * `OAorder` (optional) : method for orbital advection algorithm. Choices: 
    * `0` (*default*) : without orbital advection
    * `1` : with orbital advection using 1st-order operator splitting
    * `2` : with orbital advection using 2nd-order operator splitting
  * `qshear` (optional) : shear rate in shearing box
  * `Omega0` (optional) : orbital frequency in shearing box or angular velocity of the rotating system in cylindrical or spherical polar coordinates
  * `shboxcoord` (optional) : shear direction in shearing box. Choices: 
    * `1` (*default*) : x-y shear
    * `2` : 2D x-z shear
 
* `<coord>` (depends) : parameters for GR coordinate system
  * `m` (depends) : mass of black hole
  * `a` (depends) : spin of black hole
  * 
* `<problem>` (optional) : problem-specific parameters

#### Changes from Athena++
In many instances, options that were specified at compile time in Athena++ are now specified at run time.  For example, the number of ghost zones, reconstruction algorithm, Riemann solver, ... TODO(@pdmullen).