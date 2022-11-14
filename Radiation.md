# Radiation Transport

`AthenaK` contains a physics module capable of integrating the time-dependent, frequency-integrated, general relativistic radiation transport equation in stationary spacetimes:


```math
    \frac{\partial \left( n^0 n_0 I \right) }{\partial t} + \frac{1}{\sqrt{-g}} \frac{\partial}{\partial x^i} \left(\sqrt{-g} n^i n_0 I \right) + \frac{1}{\sin \zeta} \frac{\partial}{\partial \zeta} \left( \sin \zeta \; n^\zeta n_0 I \right) + \frac{\partial}{\partial \psi} \left(n^\psi n_0 I \right) = n_0 \left(j - \alpha I \right)
```

This flux conservative equation (see [Davis & Gammie 2019](https://arxiv.org/abs/1911.07950)) expresses the time derivative of a "conserved" intensity $`n^0 n_0 I`$ as the divergence of fluxes, both spatial (second term) and angular (third and fourth terms).  The final term expresses the source term associated with changes in intensity due to emission and absorprtion/scattering.  Albeit $`\sqrt{-g}`$ appears in the equation above, one will not immediately see these factors in the code base, as `AthenaK` only permits the Minkowski and Cartesian Kerr-Schild metrics for which yield $`\sqrt{-g} = 1`$.

Radiation transport can be enabled in `AthenaK` by simply including the `<radiation>` block in an input file with the appropriate, accompanying mandatory parameters (see [Input File](https://gitlab.com/theias/hpc/jmstone/athena-parthenon/athenak/-/wikis/The-Input-File)).  Currently, radiation in `AthenaK` requires that `<coord>/general_rel=true`.  That is to say, radiation is currently incompatible with Newtonian or SR flows (however, flat space _is_ permitted via `<coord>/general_rel=true` and `<coord>/minkowski=true`).  

# Intensities and the Tetrad Frame

![geo](uploads/21fa2f5641f98cf2aa318d83720da7c0/geo.jpg)

Integrating the time-dependent transport equation requires a discretization for radiation angular space.  We have opted to adopt a geodesic mesh (pictured above) for this purpose.  The geodesic grid is constructed via the non-recursive refinement strategy of [Wang & Lee (2011)](https://epubs.siam.org/doi/10.1137/090761355). The geodesic mesh discretizes the unit sphere into hexagons and pentagons, with a total number of angles specified by the level of refinement:

```math
n_\mathrm{angles} = 5 \cdot (2 \; n_{\mathrm{level}}^2) + 2
```

The refinement level `<radiation>/nlevel` must be specified in the input file for a radiation-enabled calculation.  
The intensity $`I`$ is defined in an orthonormal tetrad frame.  Radiation angular space can be described in spherical polar coordinates:

```math
\hat{n}^0 = 1 \\
\hat{n}^1 = \sin \zeta \cos \psi \\
\hat{n}^2 = \sin \zeta \sin \psi \\
\hat{n}^3 = \cos \zeta
```

If a user wishes, the spherical polar coordinate system describing radiation angular space can be rotated to reduce alignment with the spatial grid via `<radiation>/rotate_geo=true`.  In all cases, the resultant $\hat{n}^{\hat{\mu}}$ computed at cell centers are stored in the `Radiation` class member `DualArray2D<Real> nh_c`.

The intensity (and hence geodesic grid) are defined in an orthonormal tetrad frame.  Tetrads  frame components $`e^{\mu}_{\hat{\alpha}}`$ obeying $`g_{\mu \nu} e^{\mu}_{\hat{\alpha}} e^{\nu}_{\hat{\beta}} = \eta_{\hat{\alpha} \hat{\beta}}`$ inform the transformation between the coordinate frame and the tetrad frame and are used to set the coefficients $`n^0`$, $`n_0`$, and $`n^i`$ in the transport equation.  Tetrad frame components $`e^{\mu}_{\hat{\alpha}}`$, Ricci rotation coefficients $`\omega^{\hat{\gamma}}_{\hat{\alpha} \hat{\beta}}`$, and tetrad derivatives are used to compute $`n^\zeta`$ and $`n^\psi`$.