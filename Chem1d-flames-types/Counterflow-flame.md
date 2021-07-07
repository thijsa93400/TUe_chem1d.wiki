### Counter Flow Flames Description
Counterflow flames, as the name suggests, are the flames formed during the encounter of two opposite jets, which can be mixed or non-premixed. 
Due to the nature of the flow, a flame will form in between the two jets as they bend in orthogonal directions, which causes the flow (and thus the flame) to stretch. These flames are essential are used for fundamental studies as they exhibit predictable behavior.

![Jeroen-CF-Flame](uploads/491f6a185307b29914c663627cc003f2/Jeroen-CF-Flame.png)
*Schematic overview of the premixed counterflow configuration. The gray regions indicate the flame fronts. The curved lines indicate the flow direction. Source: J. van Oijen (2002)*

One question that might arise from the Figure is, _how can this multidimensional system be represented by a one-dimensional model?_ and the answer is found in the essence of counterflow flames: **stretch**. Stretch is the phenomenon that makes counterflow flames such a relevant canonical type of flame as it can represent many other types of flames by varying the stretch rate. See **Link to the theory here**

## Important settings

To set up a counterflow diffusion flame in CHEM1D, the following options need to be included in the 'settings.csf' file.

The counterflow flame with potential flow boundary conditions is denoted as: 
``` 
[MODEL_FLAMETYPE]
COUNTERFLOW
```
The mixture fraction ($`Z`$) of reactants at the left and right side boundaries of the computational domain is defined through the option:
``` 
[BOUNDARY_MIXTURECALCULATION]           
MIXTUREFRACTION
```
The mixture fraction is calculated following the definition given by Bilger (_cf_. Combustion & Flame, 1990). Accordingly, the fuel ($`Z\!=\!1`$) is stream is assumed to enter from the left side boundary, and the oxidizer ($`Z\!=\!0`$) is injected from the right side boundary through the option:
```
[BOUNDARY_MIXTUREFRACTION]             
1.000      0.000
```

To account for the multidimensional effects, in the unidimensional configuration of counterflow diffusion flame, a transport equation is solved for the strain rate field $`K`$. This differential equation for strain rate is essentially derived from the momentum equation in the transverse direction. Therefore, to define the boundary conditions for $`K`$, in the counterflow burner, the applied strain rate ($`a`$) is specified at the oxidizer side boundary through a potential flow approximation. The applied strain rate $`a`$ refers to the local velocity gradient at the oxidizer boundary as: 
```math
a=-\frac{\partial u}{\partial x}\rvert_{ox}=\frac{\partial v}{\partial y}\rvert_{ox}
```
In the setup file, the option to specify $`a`$ is: 
```
[STRAINANDCURVATURE_STRAIN]          
120
``` 
## Example
This example is the same as the **case2**. A non-premixed counterflow flame of methane-air

![CounterFlowExample](uploads/ba359df9fd591f5309e362092146a990/CounterFlowExample.png)
*Example of a steady counterflow flame*

In the previous figure, the behavior of some of the most important variables is depicted. It can be seen that the composition of fuel and oxidizer is opposite, and that the highest concentration of one of the product species ($CO_2$) correlates with the highest temperature. This region of high gradients is where the flame is located in the domain. 

## Relevant literature
To know more about counter flow flames, the following literature is recommended:
- Williams, F., 1985, _Combustion Theory_ 2Ed.
- van Oijen, J., 2002, _Flamelet-Generated Manifolds: Development and Application to Premixed Laminar Flames_
- Vasavan A., et.al., 2018, _Numerical Study on the Autoignition of Biogas in Moderate or Intense Low Oxygen Dilution Nonpremixed Combustion Systems_