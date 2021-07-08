Spherically expanding flames in an open domain can be simulated in CHEM1D using the flame type `BALL`. This flame type prescribes a symmetry boundary at the left side of the domain and in the right side, fixed values are prescribed. The mixture can be ignited using several ignition methods. THe flame geometry can also be prescribed.

For this flame type the left boundary should begin at _x=0_

### Settings

```
[MODEL_FLAMETYPE]
BALL

[MODEL_SIMULATIONTYPE]
TIMEDEPENDENT

[TIMESTEPPER_MAXSIMULATIONTIME]
1

[BOUNDARY_EQUIVALENCERATIO]
1 1

[GRID_LEFTBOUNDARY]
0

[GRID_RIGHTBOUNDARY]
2

[STRAINANDCURVATURE_FLAMEGEOMETRY] #Select: FLAT, SPHERICAL,   CYLINDRICAL
SPHERICAL
```

<figure>
<div style="text-align:center"><img src="../uploads/Temperature_ball.gif" style="width:100%"/>
<figcaption align = "center" style="width:100%"><i>Fig.1 : An example for adiabatic freely propagating premixed flames. Here a hydrogen flame of equivalence ratio of 1.4 with inlet temperature 300K is shown.</b></figcaption>
</figure>