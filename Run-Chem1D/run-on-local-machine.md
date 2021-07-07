Any Chem1d simulation requires the following input files

[[_TOC_]]

## defaults.csf
defaults.csf contains all the default input settings for the simulation. Users are not advised to change settings here. Instead, adapt settings in [settings.csf](#settings.csf) is a better choice. 

## settings.csf
It is structured like: 
<details><summary>Solver</summary>

[SOLVER_CONVERGENCE]: convergence criteria.

[SOLVER_MAXIMUMITERATIONS]: if the convergence criteria is not met, the solver will stop after this number of iterations.

[SOLVER_DIFFERENTIALSCHEME]: numerical scheme for the derivatives.

[SOLVER_TIMEINTERGRATION]: integration scheme for time derivatives.

</details>
<details><summary>Models</summary>

[MODEL_FLAMETYPE]: physical configuration of flames, for more detail please visit XXX.

[MODEL_SIMULATIONTYPE]: steady or unsteady flames. Transient simulation uses TIMEDEPENDENT; steady-state simulation uses STATIONARY.

[MODEL_TRANSPORT]: species transport model, for more detail please visit XXX
[MODEL_THERMALDIFFUSION]: toggle for thermal diffusion.

[MODEL_CHEMISTRY]: detailed or FGM chemistry. If FGM is used, please also include FGM table in the folder.

[MODEL_RADIATION]: switch for radiation model.

</details>
<details><summary>Time step control</summary>

[TIMESTEPPER_INITIALTIMESTEP]: specifies the time-step at the beginning of the simulation.

[TIMESTEPPER_MINIMUMTIMESTEP]: specifies the least value the time-step can achieve during the simulation.

[TIMESTEPPER_MAXIMUMTIMESTEP]: specifies the highest value the time-step can achieve during the simulation.

[TIMESTEPPER_MAXSIMULATIONTIME]: specifies the physical time window of the simulation.
 
[TIMESTEPPER_OUTPUTSTEP]: specifies the number of time iteration before the time-step variables are written as an output.

</details>
<details><summary>Boundary</summary> 
[BOUNDARY_MASSFLOW]: specifices the mass flow at the boundary, only for burner-stabilized flames.

[BOUNDARY_INLETVELOCITY]: specifices the mass flow at the boundary, only for burner-stabilized flames.

[BOUNDARY_EQUIVALENCERATIO]: specifies, respectively, the left and right boundaries' equivalence ratio. 

[BOUNDARY_MIXTUREFRACTION]: specifies, respectively, the left and right boundaries' mixture fraction. 

[BOUNDARY_INLETTEMPERATURE]: specifies, respectively, the left and right boundaries' inlet temperature. 

[BOUNDARY_INLETPRESSURE]: specifies the uniform pressure along the 1D domain.

[BOUNDARY_MIXTURECALCULATION]: specifies the quantity to be used in the upcoming gas mixture voices.

</details>
<details><summary>Gas mixture</summary>

[GASMIXTURE_MIXTURECOMPOSITION]: specifies the gas mixture composition in mole fractions by means of the quantity specified in [BOUNDARY_MIXTURECALCULATION].

[GASMIXTURE_FUELCOMPOSITION]: specifies the fuel mixture composition in mole fractions by means of the quantity specified in [BOUNDARY_MIXTURECALCULATION].

[GASMIXTURE_OXIDIZERCOMPOSITION]: specifies the oxydizer mixture composition in mole fractions by means of the quantity specified in [BOUNDARY_MIXTURECALCULATION].

[GASMIXTURE_BATHGAS]: specifies the inert gas present in the gas mixture.

</details>
<details><summary>Grid</summary>

[GRID_NUMBEROFPOINTS]: specifies the size of the mesh.
[GRID_WEIGHT]: specifies the weight, by means of a value between 0 and 1, that a certain variable has in influencing the regridding operation. Higher value means higher importance.

[GRID_SETTOZERO]:

[GRID_REGRID]: activate/deactivate regridding operation.

[GRID_UNIFORMITYMESH]: specifies the uniformity of the grid. 

[GRID_MESHRATIO]: specifies the aspect ratio of the grid.

[GRID_LEFTBOUNDARY]: specifies the position of the left boundary in centimeters.

[GRID_RIGHTBOUNDARY]: specifies the position of the right boundary in centimeters.

[GRID_FIXEDPOINT]:

[GRID_ADAPTATIONINTERVAL]:

[GRID_INTERPOLATION]: specifies the scheme to interpolate the grid with.

</details>
<details><summary>Pre-processing</summary>

[PREPROCESSING_STARTSOLUTIONFILE]: specifies the name of the solution file to start the simulation from. This needs to be present within the case folder.

[PREPROCESSING_REACTIONMECHANISMFILE]: specifies the name of the simulation's reaction mechanism file. This needs to be present within the case folder.

</details>
<details><summary>Post-processing</summary>

[POSTPROCESSING_OUTPUTFILES]: specifies how the output file should be written in terms of mass, molar fraction, concentration, Lewis number...

[POSTPROCESSING_USEROUTPUT]: defined by user in postprocessing.f

[POSTPROCESSING_SENSITIVITY]:

</details>
<details><summary>Others</summary>

[STRAINANDCURVATURE_FLAMEGEOMETRY]: specifies the geometry of the flame to be simulated.

[STRAINANDCURVATURE_CURVATURE]: specifies the curvature (i.e. 1/radius) of the flame in $`cm^{-1}`$.

[STRAINANDCURVATURE_STRAIN]: specifies the strain rate of the flame in $`s^{-1}`$.

[STRAINANDCURVATURE_STRDOMLEFT]:

[STRAINANDCURVATURE_STRDOMRIGHT]:

[STRAINANDCURVATURE_FILE]: specifies the name of the file that contains the stretch input data.


</details>
## chemical mechanism

## Lewis number
## Initial guess
