`AthenaK` code units are dimensionless. The `<units>` infrastructure is designed to convert physical variables to an equivalent dimensionless quantity in code by a scaling factor, and vice versa. For any variable $`u`$, we denote its units as $`u_0`$, its value in code units as $`u_\mathrm{code}`$, and its value in physical units (e.g., cgs units) as $`u_\mathrm{phy}`$. Then we have

```math
    u_\mathrm{code}=u_\mathrm{phy}/u_0 \Longleftrightarrow u_\mathrm{phy}=u_\mathrm{code}u_0
```

For a unit system, the basic units include:
- length unit, $`l_0`$
- time unit, $`t_0`$
- mass unit, $`m_0`$

Then, other units can be derived from these three units, e.g., velocity unit $`v_0=l_0/t_0`$, density unit $`\rho_0=m_0/l_0^3`$, energy unit $`e_0=m_0v_0^2`$, and pressure unit $`P_0=e_0/l_0^3`$. As an option, mean molecular weight, $`\mu`$, can also be included in the units system to determine temperature unit. The temperature unit is given by $`T_0=P_0\mu m_\mathrm{H}/(\rho_0k_\mathrm{B})=v_0^2\mu m_\mathrm{H}/k_\mathrm{B}`$, where $`k_\mathrm{B}`$ is the Boltzmann constant and $`m_\mathrm{H}`$ is the atomic mass unit. In this way, we have $`P_\mathrm{code}=\rho_\mathrm{code}T_\mathrm{code}`$ in code.

The units system is initialized by the `<units>` block in the input file, including length, `length_cgs`, mass, `mass_cgs`, and time, `time_cgs`. As an option, mean molecular weight can also be initialized by `mu`. Default units are cgs units with $`\mu=1`$ if `<units>` block is added.


As an example, for simulations of the interstellar medium, a useful unit system is

```
<units>
length_cgs  = 3.0856775809623245e+18  # length is 1 pc
mass_cgs    = 6.195900228622575e+31   # number density is 1 cm^-3
time_cgs    = 3.15576e+13             # time is 1 Myr
mu          = 1.27                    # mean molecular weight
```

## Relativity
TODO(@pdmullen)

## Radiation
TODO(@pdmullen)