### Counter Flow Flames Description
Counterflow flames, as the name suggests, are the flames formed during the encounter of two opposite jets, which can be mixed or non-premixed. 
Due to the nature of the flow, a flame will form in between the two jets as they bend in orthogonal directions, which causes the flow (and thus the flame) to stretch. These flames are essential are used for fundamental studies as they exhibit a predictable behavior.

![Jeroen-CF-Flame](uploads/491f6a185307b29914c663627cc003f2/Jeroen-CF-Flame.png)
alt="{{ include.description }}">
<figcaption>{{ include.description }}</figcaption>

## Important settings

To set up a counterflow diffusion flame in CHEM1D, the following options need to be included in the 'settings.csf' file.

The counterflow flame with potential flow boundary conditions is denoted as: 
``` 
[MODEL_FLAMETYPE]
COUNTERFLOW
```

## Example