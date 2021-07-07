# General description
The _PLUGFLOW_ model does not have to be limited to the simulation of flames, since it simulates a free stream flow. The model type is very similar to the _FREE_, except that no algebraic equation is solved for the mass flow. As such, the flame is allowed to wander freely throughout the domain instead the mass flow is fixed at a user-defined value.

# Boundary conditions
If _[BOUNDARY_INLETVELOCITY]_ is non-zero it will be used and a velocity constraint is applied to the inlet, else _[BOUNDARY_MASSFLOW]_ is used and a mass flow constraint is applied to the inlet.

# Example
As an example, case8, the initial field is provided by the result of a _FREE_ flame and the mass flow should be set to the mass burning rate.
A time depend problem is then solved in which oscillations to the inlet velocity are provided. Realize that, given enough time steps, the flame will, due to numerical errors, leave the domain. But if only a few oscillations are simulated and every new case is initialized with a proper initial field, this should not be a problem.

When investigating iron combustion this model can also be used to simulate drop tube experiments.

# Important
This model should not be used to compute burning rates, but it is useful for the investigation of transient freely propagating flames.

Technically it is not an accurate resemblance of a _PLUGFLOW_ as diffusion is considered here. 

```math
c_v = \frac{1}{2}
```
```math
c_p = \frac{3}{4}
```