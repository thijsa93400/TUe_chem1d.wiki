CHEM1D can simulate premixed adiabatic flames using the keyword `[FREE]`. An inflow boundary condition is used on the left of the domain, which balances the massflow in such a way that at _x=0_ the value of a selected variable is at a secified value. An outflow boundary condition is implemented at the right of the domain. This flame type can be used to compute fundamental flame parameters such as flame speed, mass burning rate, flame thickness etc.

### Settings
```code
[MODEL_FLAMETYPE]
FREE

[MODEL_SIMULATIONTYPE]
STATIONARY

[GRID_FIXEDPOINT]
Temp -50
```
`[GRID_FIXEDPOINT]` defines the variable and the value at _x=0_. When a negative number is used for this option, the value at _x=0_ will be higher than the inlet value by the value specified and if the value is positive then the absolute value will be selected at _x=0_.

### Considerations

For adiabatic flames the domain must be long enough such that there is sufficient length for 

<figure>
<div style="text-align:center"><img src="../uploads/Free_flame_H2.png" style="width:100%"/>
<figcaption align = "center" style="width:100%"><i>Fig.1 : An example for adiabatic freely propagating premixed flames. Here a hydrogen flame of equivalence ratio of 1.4 with inlet temperature 300K is shown.</b></figcaption>
</figure>