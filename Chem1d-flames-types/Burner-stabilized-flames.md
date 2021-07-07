# General description
Premixed flat flames are often stabilized on porous or perforated plate burners.
The fuel-air mixture flows through the burner and is ignited downstream of it. A premixed flame will form and propagate towards the burner if the flame speed is higher than the mixture velocity. When the flame comes close to the burner, it will loose heat to it and cools down. As a result the flame speed will decrease. When the flame speed equals the gas velocity, a steady situation is reached and the flame is stabilized on or partially inside the burner.

# Domain and boundary conditions
The computational domain starts upstream of the burner with an inlet boundary condition. Temperature and composition of the mixture are prescribed as well as the mass flux using the keyword `[BOUNDARY_MASSFLOW]`. When a non-zero value is given at the option `[BOUNDARY_INLETVELOCITY]`, it will be used as inlet velocity, overwriting the `[BOUNDARY_MASSFLOW]` option. The right boundary of the domain is an outflow boundary. 

The porous burner is located between $`x=-L`$ and $`x=0`$. There are three different ways to model the burner, which is controlled by the `[SOLID_TWALL]` option:
1. When a negative value is entered ($`T_\mathrm{wall} < 0`$), the burner is modeled as iso-thermal with infinite cooling capacity, such that the gas temperature equals the burner temperature: $`T_\mathrm{gas} = T_\mathrm{burner} = - T_\mathrm{wall}`$.
2. When a positive is given ($`T_\mathrm{wall} > 0`$), the burner is modeled as isothermal, $`T_\mathrm{burner} = T_\mathrm{wall}`$, but with a finite heat transfer rate. This means that the gas temperature follows from the enthalpy equation, which is extended with a volumetric heat transfer term, $`Q = \alpha S (T_\mathrm{gas} - T_\mathrm{burner})`$, in which $`\alpha`$ is the heat transfer coefficient and $`S`$ the specific surface area [cm^2/cm^3].
3. When $`T_\mathrm{wall}`$ is set to zero, conjugate heat transfer is included and a heat equation is solved for the burner temperature. At both ends of the burner, surface radiation to the environment is included. 

The properties of the burner (length, porosity, density, heat capacity, conductivity, emissivity, heat transfer coefficient, specific surface) are set using the `[SOLID_*]` keywords.

# Example and settings
As an example, we will discuss the burner-stabilized flame simulation that is provided as test case in the repository. The keyword to start a burner-stabilized flame is entered as follows
```
[MODEL_FLAMETYPE]
BURNERSTABILIZED
```
The properties of the burner are set as follows:
```
[SOLID_LCERAMIC]                        => Burner thickness (cm)
0.1
[SOLID_VOLUMETRICPOROSITY]              => Burner porosity (cm^3/cm^3)
0.90
[SOLID_SPECIFICSURFACE]                 => Burner internal specific surface (cm^2/cm^3)
50.0                                          
[SOLID_ALPHA]                           => Heat transfer coefficient J/(cm^2.K.s)  alpha = A + B*T
0.04       0.000
[SOLID_CONDUCTIVITY]                    => Unit : J/(cm.K.s)  lambda = A + B*T
0.020      0.000
[SOLID_HEATCAPICITY]                    => Unit : J/(g.K)     cp = A + B*T
1.300      0.000
[SOLID_DENSITY]                         => Unit : g/cm^3
3.0
[SOLID_EMISSIVITY]                      => Unit : -
0.85
[SOLID_TSURROUNDINGS]                   => Unit : K
293.0
```
