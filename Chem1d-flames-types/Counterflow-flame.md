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

## Example