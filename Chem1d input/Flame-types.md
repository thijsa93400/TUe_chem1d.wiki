# Flame types
Chem1d can simulate several different flame types, here we will discuss all of them and some practical use cases.
The flame type can be set by changing the value of `[MODEL_FLAMETYPE]`.

## Freely propagating adiabatic premixed flames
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

## Burner stabilized
The _BURNERSTABILIZED_ model is used to simulate a flame stabilized by heat loss to a burner deck.
In this simulation, the inlet mass flow is fixed and determined by `[BOUNDARY_INLETVELOCITY]` or `[BOUNDARY_MASSFLOW]`.
Of course, the mass flow should be less than the laminar mass burning rate otherwise the flame will blow-off.
The end of the burner deck is always located at x=0, while _[SOLID_LCERAMIC]_ can be used to set the width of the burner deck.
Meaning _[SOLID_LCERAMIC]_ 0.5 sets the burner deck from x=-0.5 to x=0.

A key parameter in this model is _[SOLID_TWALL]_.
If a negative value is used an ideal burner is assumed, in this model the burner deck and gas temperature inside the burner deck are fixed to the absolute value of what is provided.
When zero is used an adiabatic burner deck is assumed, i.e., heat loss by the incoming cold-flow is equal to the heat gained on the hot side.
As such, neither the burner deck temperature nor the gas temperature is fixed.
Finally, when a positive value is used only the burner deck temperature is fixed and the gas temperature follows from heat transfer.

## Plug flow
The _PLUGFLOW_ model does not have to be limited to the simulation of flames, since it simulates a free stream flow.
The model type is very similar to the _FREE_, except that no algebraic equation is solved for the mass flow.
As such, the flame is allowed to wander freely throughout the domain instead the mass flow is fixed at a user-defined value.
If _[BOUNDARY_INLETVELOCITY]_ is non-zero it will be used and a velocity constraint is applied to the inlet, else _[BOUNDARY_MASSFLOW]_ is used and a mass flow constraint is applied to the inlet.
This model should not be used to compute burning rates, but it is useful for the investigation of transient freely propagating flames.
As an example, case8, the initial field is provided by the result of a _FREE_ flame and the mass flow should be set to the mass burning rate.
A time depend problem is then solved in which oscillations to the inlet velocity are provided.
Realize that, given enough time steps, the flame will, due to numerical errors, leave the domain.
But if only a few oscillations are simulated and every new case is initialized with a proper initial field, this should not be a problem.

When investigating iron combustion this model can also be used to simulate drop tube experiments.
