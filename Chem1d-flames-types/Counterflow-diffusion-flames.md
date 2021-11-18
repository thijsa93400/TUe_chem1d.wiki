# General description
Counterflow flames, as the name suggests, are the flames formed during the encounter of two opposite jets, which can be mixed or non-premixed. 
Due to the nature of the flow, a flame will form in between the two jets as they bend in orthogonal directions, which causes the flow (and thus the flame) to stretch. These flames are essential are used for fundamental studies as they exhibit predictable behavior.

![Jeroen-CF-Flame](uploads/491f6a185307b29914c663627cc003f2/Jeroen-CF-Flame.png)
*Schematic overview of the premixed counterflow configuration. The gray regions indicate the flame fronts. The curved lines indicate the flow direction. Source: J. van Oijen (2002)*

One question that might arise from the Figure is, _how can this multidimensional system be represented by a one-dimensional model?_ and the answer is found in the essence of counterflow flames: **stretch**. Stretch is the phenomenon that makes counterflow flames such a relevant canonical type of flame as it can represent many other types of flames by varying the stretch rate. See **Link to the theory here**

# Burner configurations

## Steady planar counterflow burner

To set up a counterflow diffusion flame in CHEM1D, the following options need to be included in the ``'settings.csf'`` file.

Steady-state simulations are set up using the option: 
``` 
[MODEL_SIMULATIONTYPE]                 
STATIONARY
``` 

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
The mixture fraction is calculated following the definition given by Bilger (_cf_. Combustion & Flame, 1990). Accordingly, the fuel ($`Z\!=\!1`$) stream is assumed to enter from the left side boundary, and the oxidizer ($`Z\!=\!0`$) is injected from the right side boundary through the option:
```
[BOUNDARY_MIXTUREFRACTION]             
1.000      0.000
```

To account for the multidimensional effects, in the unidimensional configuration of a counterflow diffusion flame, a transport equation is solved for the strain rate field $`K`$. This differential equation for strain rate is essentially derived from the momentum equation in the transverse direction. Therefore, to define the boundary conditions for $`K`$, in the counterflow burner, the applied strain rate ($`a`$) is specified at the oxidizer side boundary through a potential flow approximation. The applied strain rate $`a`$ refers to the local velocity gradient at the oxidizer boundary as: 
<!-- $$
\Large a=-\frac{\partial u}{\partial x}\rvert_{o}=\frac{\partial v}{\partial y}\rvert_{o}
$$ --> 

<div align="center"><img style="background: white;" src="https://render.githubusercontent.com/render/math?math=%5CLarge%20a%3D-%5Cfrac%7B%5Cpartial%20u%7D%7B%5Cpartial%20x%7D%5Crvert_%7Bo%7D%3D%5Cfrac%7B%5Cpartial%20v%7D%7B%5Cpartial%20y%7D%5Crvert_%7Bo%7D"></div>
In the setup file, the option to specify $`a`$ is: 
```
[STRAINANDCURVATURE_STRAIN]          
120
```
In this configuration, the flame stagnation plane (position at which $`u\!=\!0`$) is fixed at $`x\!=\!0`$. Therefore, the domain dimensions do not carry any physical meaning. However, the domain should be sufficiently large to capture the flame structure without the interference of boundaries.


### Example
This example is the same as the **case2**. A non-premixed counterflow flame of methane 

![CounterFlowExample](uploads/ba359df9fd591f5309e362092146a990/CounterFlowExample.png)
*Example of a steady counterflow flame*

In the above figure, a typical flame structure of the counterflow flame is depicted. It can be seen that the composition of fuel and oxidizer are on opposite boundaries. Furthermore, the peak concentration of one of the product species ($`\mathrm{CO}_\mathrm{2}`$) correlates with the highest temperature position. This region of high gradients indicates the location of the flame in the domain. 

## Steady cylindrical counterflow burner

In this configuration, fuel and oxidizer streams are assumed to be injected from cylindrical nozzles. In contrast to the above-mentioned counterflow burner, the governing equations of the combustion system are solved in a cylindrical coordinate system. Therefore, in this case, the strain rate equation (derived from the momentum equation in the radial direction) also includes the additional effect of cylindrical geometry.

This burner configuration can be simulated with the option:
``` 
[MODEL_FLAMETYPE]
COUNTERFLOWCYL
```
The rest of the boundary conditions remain identical to the ones specified for the counterflow burner mentioned in the previous case.

## Steady opposed-jet burner

In this configuration, plug flow type boundary conditions are employed. In other words, $`K\!=\!0`$ at the fuel and oxidizer boundaries. This flame configuration can be simulated using the option:
``` 
[MODEL_FLAMETYPE]
OPPOSEDJETS
```
For this type of configuration, the distance between the fuel and oxidizer nozzle is an important parameter. For example, the computational domain (in cm) can be specified through the following options:
```
[GRID_LEFTBOUNDARY]                    
-0.625
[GRID_RIGHTBOUNDARY]                    
0.625
```
Since the plug flow boundary conditions are used, the inflow velocities (hence the mass flux) of reactants need to be provided to close the problem. The inflow velocity (in cm/s) at the left-side boundary (generally fuel) can be specified using the option:
```
[BOUNDARY_INLETVELOCITY]               
19.0246 
```
The velocity of the right-side boundary (oxidizer) is calculated by imposing the momentum balance through the expression:
```math
\rho_f u_f^2 = \rho_o u_o^2
```
where $`f`$ and $`o`$ subscripts indicate the conditions at the fuel and oxidizer boundaries, respectively. Boundary conditions related to the mixture fraction remain identical to the earlier counterflow flame case.


## Unsteady igniting counterflow flame
### Step 1: the frozen solution
It must be noted that an igniting counterflow flame must use pure mixing (without any reaction) as the initialization. In order to obtain the inert mixing, chemical reactions are first artificially turned off by declaring "FROZEN" as the flame type:
```
[MODEL_CHEMISTRY]
FROZEN
```
The solution shall then be used as the initialization of the igniting flame in another folder.
### Step 2: the igniting flame solution
The initialization file is declared by stating a name (e.g. yistart.dat) in "PREPROCESSING_STARTSOLUTIONFILE":
```
[PREPROCESSING_STARTSOLUTIONFILE]
yistart.dat
```
The transient governing equations are solved by specifying the following in ``settings.csf``:
```
[MODEL_SIMULATIONTYPE]
TIMEDEPENDENT
```
"TIMESTEPPER_OUTPUTSTEP" is used to declare the frequency of outputting time instances:
```
[TIMESTEPPER_OUTPUTSTEP]
5
```
This number must be carefully selected as the intensively flame development around the ignition delay time shall be captured by the output. 
The following figure is typical igniting progress, viewed in a mixture fraction space.

![ignition](uploads/1fbedca11ef1fb1e31d93e1a02678c4a/ignition.png)

The ignition process in physical space can be depicted in the following Figure. Here it can be seen that at $`t =0`$ the maximum temperature is that of the hot oxidizer. As time progresses, ignition takes place and higher temperatures are reached.

![CF-goodone.T](uploads/e7d8869ba71542cbc56144a71f7f1606/CF-goodone.T.png)