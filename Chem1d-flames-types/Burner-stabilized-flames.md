# General description
Premixed flat flames are often stabilized on porous or perforated plate burners.
The fuel-air mixture flows through the burner and is ignited downstream of it. A premixed flame will form and propagate towards the burner if the flame speed is higher than the mixture velocity. When the flame comes close to the burner, it will loose heat to it and cools down. As a result the flame speed will decrease. When the flame speed equals the gas velocity, a steady situation is reached and the flame is stabilized on or partially inside the burner.

# Domain and boundary conditions
The computational domain starts upstream of the burner with an inlet boundary condition. Temperature and composition of the mixture are prescribed as well as the mass flux using the keyword `[BOUNDARY_MASSFLOW]`. When a non-zero value is given at the option `[BOUNDARY_INLETVELOCITY]`, it will be used as inlet velocity, overwriting the `[BOUNDARY_MASSFLOW]` option. The right boundary of the domain is an outflow boundary. 

The porous burner is located between $`x=-L`$ and $`x=0`$. There are three different ways to model the burner, which is controlled by the `[SOLID_TWALL]` option:
1. When a negative value is entered ($`T_\mathrm{wall} < 0`$), the burner is modeled as iso-thermal with infinite cooling capacity, such that the gas temperature equals the burner temperature: $`T_\mathrm{gas} = T_\mathrm{burner} = - T_\mathrm{wall}`$.
2. When a positive is given ($`T_\mathrm{wall} > 0`$), the burner is modeled as isothermal, $`T_\mathrm{burner} = T_\mathrm{wall}`$, but with a finite heat transfer rate. This means that the gas temperature follows from the enthalpy equation, which is extended with a volumetric heat transfer term, $`Q = \alpha (T_\mathrm{gas} - T_\mathrm{burner})`$.
3. When $`T_\mathrm{wall}`$ is set to zero, conjugate heat transfer is included and a heat equation is solved for the burner temperature. At both ends of the burner, surface radiation to the environment is included. 

The properties of the burner (length, porosity, density, heat capacity, conductivity, emissivity, heat transfer coefficient, specific surface) are set using the `[SOLID_*]` keywords.

# Example settings
As an example
