This tutorial provides a basic introduction to running `AthenaK`.  It is where all new users should start. It is based on the `Athena++` Tutorial, which is recommended for further reference.

### Contents

1. Hydrodynamics and MHD
2. SMR and AMR
3. Special and General Relativity
4. Radiation (Magneto)hydrodynamics
5. Running on a Single GPU
6. Running on Multiple GPUs 

# General Relativistic Radiation (Magneto)hydrodynamics
In the following, we present a quick tutorial for running general relativistic radiation magnetohydrodynamics in `AthenaK`.  We walk through three test problems, each incrementing difficulty, starting with the 1D Hohlraum test (vacuum transport), moving on to the thermal relaxation test (radiation hydrodynamics), and finishing with radiating black hole accretion flows (general relativistic radiation magnetohydrodynamics).

## 1D Hohlraum
[Ryan & Dolence (2019)](https://arxiv.org/abs/1907.09625) presented the Hohlraum streaming test whereby the time evolution of a radiation field is tracked after initializing a boundary of a 1D domain with an isotropic radiation field (with radiation energy density $`R^{00}_\mathrm{boundary} = 1`$). From simple geometric arguments, one can find an analytic solution for the coordinate frame radiation energy density $`R^{00}`$ at time $`t`$ and position $`x`$:

```math
R^{00}_\mathrm{analytic} = \frac{1}{2} \left( 1 - \frac{x}{t} \right )
```

This will be the first problem we tackle in this tutorial.  Let's begin by building `AthenaK` on an x86 compatible processor (see [Build](https://gitlab.com/theias/hpc/jmstone/athena-parthenon/athenak/-/wikis/Build)).  From within the `AthenaK` main directory, running
```
cmake -B build 
```
creates a build directory for `AthenaK` called `build`.  Let's dive into `build/src`,
```
cd build/src/
```
and make the executable:
```
make -j
```
Next, let's next inspect the input file for the 1D Hohlraum test included in `inputs/tests/hohlraum_1d.athinput` relative to the `AthenaK` main directory.  The `<time>` block
```
<time>
evolution  = dynamic  # dynamic/kinematic/static
integrator = rk2      # time integration algorithm
cfl_number = 0.5      # The Courant, Friedrichs, & Lewy (CFL) Number
nlim       = -1       # cycle limit
tlim       = 0.75     # time limit
```
reports that we will run the simulation (1) using a second order RK2 integrator (Heun's method), (2) with a CFL number equal to 0.5, and (3) to a final time `tlim = 0.75` without a cycle limit `nlim = -1`.   Next, let's move on to the `<mesh>` input file block:
```
<mesh>
nghost = 2         # Number of ghost cells
nx1    = 128       # Number of zones in X1-direction
x1min  = 0.0       # minimum value of X1
x1max  = 1.0       # maximum value of X1
ix1_bc = inflow    # inner-X1 boundary flag
ox1_bc = outflow   # outer-X1 boundary flag

nx2    = 1         # Number of zones in X2-direction
x2min  = -0.5      # minimum value of X2
x2max  = 0.5       # maximum value of X2
ix2_bc = periodic  # inner-X2 boundary flag
ox2_bc = periodic  # outer-X2 boundary flag

nx3    = 1         # Number of zones in X3-direction
x3min  = -0.5      # minimum value of X3
x3max  = 0.5       # maximum value of X3
ix3_bc = periodic  # inner-X3 boundary flag
ox3_bc = periodic  # outer-X3 boundary flag
```
Here, we see the problem has been specified to be 1D (with `<mesh>/nx2 = <mesh>/nx3 = 1`).  We will resolve a $x \in [0, 1]$ spatial domain with `<mesh>/nx1=128` zones.  At the inner `X1` boundary condition, we will invoke `ix1_bc=inflow` boundary conditions corresponding to an isotropic radiation source.  The outer X1 boundary condition will be `ox1_bc=outflow`.

Next, onto the `<coord>` block:
```
<coord>
general_rel = true    # w/ general relativity
minkowski = true      # Minkowski flag
```
This problem is carried out in flat space, however, recall that the `AthenaK` radiation physics module requires general relativity.  Therefore, we specify `coord/general_rel=true`.  Instead of invoking the Cartesian Kerr-Schild metric for this problem, we enable flat space by specifying `<coord>/minkowski=true`.  

To enable the radiation physics module in `AthenaK`, one must include the `<radiation>` block in the input file.  
```
<radiation>
nlevel = 1              # number of levels for geodesic mesh
```
Here, `<radiation>/nlevel=1` corresponds to the refinement level of the geodesic grid used to discretize radiation angular space (see [Radiation](https://gitlab.com/theias/hpc/jmstone/athena-parthenon/athenak/-/wikis/Radiation)).  An `nlevel=1` geodesic mesh corresponds to a mere 12 angles.  

Finally, as we hope to inspect simulation output, let's designate an output block:
```
<output1>
file_type   = tab        # output format
data_format = %24.16e    # output precision
variable    = rad_coord  # choice of variables to output
dt          = 1.0        # output cadence
```
of `.tab` format, with specified output precision equal to full precision, at an output cadence larger than `<time>/tlim` such that only the initial condition and final solution are dumped.  We will output the coordinate frame radiation moments `<output1>/variable=rad_coord`.  



## Thermal Relaxation

## Radiating Tori
