# General description
Premixed flat flames are often stabilized on porous or perforated plate burners.
The fuel-air mixture flows through the burner and is ignited downstream of it. A premixed flame will form and propagate towards the burner if the flame speed is higher than the mixture velocity. When the flame comes close to the burner, it will loose heat to it and cools down. As a result the flame speed will decrease. When the flame speed equals the gas velocity, a steady situation is reached and the flame is stabilized on or partially inside the burner.

# Domain and boundary conditions
The porous burner is located between $`x=-L`$ and $`x=0`$ and the computational domain starts upstream of the burner with an inlet boundary condition. Temperature and composition of the mixture are prescribed as well as the mass flux using the keyword `[BOUNDARY_MASSFLOW]`. When a non-zero value is given at the option `[BOUNDARY_INLETVELOCITY]`, it will be used as inlet velocity, overwriting the `[BOUNDARY_MASSFLOW]` option.
