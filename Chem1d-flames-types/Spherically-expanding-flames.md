Spherically expanding flames can be simulated in CHEM1D using the flame type `BALL`. This flame type prescribes a symmetry boundary at the left side of the domain and in the right side, fixed values are prescribed. The mixture can be ignited using several ignition methods. The flame geometry can also be prescribed.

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

[IGNITION_MODEL] #Select : TEMP, CONSTANT, SMOOTH
TEMP

[IGNITION_RADIUS]
0.07
```

<figure>
<div style="text-align:center"><img src="../uploads/Temperature_ball.gif" style="width:100%"/>
<figcaption align = "center" style="width:100%"><i>Fig.1 : An example for a spherically expanding ball flame. Here a 25% hydrogen and 75% ammonia in air, flame of equivalence ratio of 1.2 with inlet temperature 300K is shown.</i></figcaption>
</figure>

For other types of ignition models, like `CONSTANT` and `SMOOTH` additional parameters have to be mentioned. For `CONSTANT` ignition an amount of energy prescribed using the option `[IGNITION_ENERGY]` in Joules acts as a source in a spherical space of prescribed ignition radius for a prescribed time period using the option `[IGNITION_TIME]`. For the `SMOOTH`option, the prescribed energy is delivered within the ignition time with a gaussian profile. `[IGNITION DELAY]` prescribes the fraction of the ignition time within which the peak energy is delivered. The ignition energy also has a smooth gaussian profile spatially which is not the case for `CONSTANT` model.

<figure>
<div style="text-align:center"><img src="../uploads/Temperature_ball_constant.gif" style="width:100%"/>
<figcaption align = "center" style="width:100%"><i>Fig.1 : An example for a spherically expanding ball flame with a constant ignition source. Here a 50% hydrogen and 50% ammonia in air, flame of equivalence ratio of 1.0 with inlet temperature 300K is shown. The ignition radius is 1 mm, ignition time 1e-4 mm and ignition energy 0.01 J.</i></figcaption>
</figure>