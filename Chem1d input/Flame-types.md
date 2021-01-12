# Flame types
Chem1d can simulate several different flame types, here we will discuss all of them and some practical use cases.
The flame type can be set by changing the value of _[MODEL_FLAMETYPE]_.

## Free flame
The _FREE_ flame is a model for a freely propagating premixed adiabatic flame.
Typical uses are the computation of laminar burning rates and the construction of premixed flamelet manifolds.
The location of the flame is maintained fixed with respect to the coordinate system.
This is achieved by solving an algebraic equation for the mass flow such that one of the variables has a fixed value at x=0.
The fixed variables and the value can be set by modifying _[GRID_FIXEDPOINT]_, in case1 _Temp_ is set to _-50_ Kelvin.
This implies that the temperature is maintained 50 Kelvin above the inlet temperature at x=0.
If a positive value would be used the temperature is not relative to the inlet temperature, e.g. _Temp 400_ would maintain the temperature at 400 Kelvin.

## Burner stabilized
The _BURNERSTABILIZED_ model is used to simulate a flame stabilized by heat loss to a burner deck.
In this simulation, the inlet mass flow is fixed and determined by _[BOUNDARY_INLETVELOCITY] or _[BOUNDARY_MASSFLOW]_.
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
