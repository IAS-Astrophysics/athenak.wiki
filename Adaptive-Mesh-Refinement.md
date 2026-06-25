# Adaptive Mesh Refinement
In addition to static refinement, AthenaK also supports adaptive mesh refinement (AMR), or updating the mesh at fixed intervals to modify where refinement regions are located according to some criteria.

As in the case of SMR, AMR is controlled through the `mesh_refinement` block:
```
<mesh_refinement>
refinement = adaptive    # enable adaptive mesh refinement
num_levels = 2           # the number of refinement levels in the mesh, including the base level
refinement_interval = 1  # check refinement criteria and load balance every n cycles
max_nmb_per_rank = 512   # the maximum number of mesh blocks per MPI rank
```

You then also set one or more refinement criteria:
```
<amr_criterion0>
# Refine on slopes of the rest-mass density > 0.5
method = slope
variable = mhd_w_d
value_max = 0.5

<amr_criterion1>
# Refine where the lab-frame density is < 1e-6
method = min_max
variable = mhd_u_d
value_min = 1e-6

<amr_criterion2>
# Refine a cube with half-width 5 around the origin
method = location
location_x1 = 0.0
location_x2 = 0.0
location_x3 = 0.0
location_rad = 5.0
```

The `<refined_region#>` blocks used for SMR can be used to seed the mesh with an initial refinement structure. However, the AMR criteria will not preserve these structures on the next refinement cycle. If parts of your mesh need to remain refined no matter what, use the `location` criterion.

## Built-in refinement criteria
The `method` parameter can take the following arguments:
* `min_max`: Refine based on the minimum or maximum of `variable`.
* `slope`: Refine based on the slope of `variable`.
* `second_deriv`: Refine based on the second derivative of `variable.
* `location`: Refine a cube centered on the specified location with a given side half-length. This is useful if part of the mesh should always be refined independent of the refinement criteria.
* `user`: Refine based on a user-specified refinement criterion in the problem generator.

Be aware that presently the only supported refinement variables for `min_max`, `slope`, or `second_deriv` are `hyd_w_d`, `hyd_u_d`, `mhd_w_d`, `mhd_u_d`, and `rad_coord_e`.

## Custom refinement criteria
TODO

## Common problems
TODO