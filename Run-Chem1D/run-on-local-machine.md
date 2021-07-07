Any Chem1d simulation requires the following input files

[[_TOC_]]

## defaults.csf
defaults.csf contains all the default input settings for the simulation. Users are not advised to change settings here. Instead, adapt settings in [settings.csf](#settings.csf) is a better choice. 

## settings.csf
It is structured like: 
<details><summary>Solver</summary>
[SOLVER_CONVERGENCE]: convergence criteria
[SOLVER_MAXIMUMITERATIONS]: if the convergence criteria is not met, the solver will stop after this number of iterations.
[SOLVER_DIFFERENTIALSCHEME]: numerical scheme for the derivatives
[SOLVER_TIMEINTERGRATION]: integration scheme for time derivatives
</details>
<details><summary>Models</summary>
[MODEL_FLAMETYPE]: physical configuration of flames, for more detail please visit XXX
[MODEL_SIMULATIONTYPE]: Steady or unsteady flames. Transient simulation uses TIMEDEPENDENT; steady-state simulation uses STATIONARY
[MODEL_TRANSPORT]: species transport model, for more detail please visit XXX
[MODEL_THERMALDIFFUSION]: toggle for thermal diffusion
[MODEL_CHEMISTRY]: detailed or FGM chemistry. If FGM is used, please also include FGM table in the folder.
[MODEL_RADIATION]: switch for radiation model.
</details>
<details><summary>Time step control</summary>
[TIMESTEPPER_INITIALTIMESTEP]           => Typical value 1.0e-6
1.0E-03
[TIMESTEPPER_MINIMUMTIMESTEP]           => Typical value 1.0e-10
1.0E-12
[TIMESTEPPER_MAXIMUMTIMESTEP]           => Typical value 1.0e-4
1.0E-03
[TIMESTEPPER_MAXSIMULATIONTIME]         => Typical value 1.0
0.5+00
[TIMESTEPPER_OUTPUTSTEP]                => Typical value 100
100
</details>
<details><summary>Boundary</summary>
[BOUNDARY_MASSFLOW]                     => Only for burnerstabilized flames
0.0
[BOUNDARY_INLETVELOCITY]                => Only for burnerstabilized flames
12.0
[BOUNDARY_EQUIVALENCERATIO]             => left and right equivalence ratio
1.000   0.000
[BOUNDARY_MIXTUREFRACTION]              => left and right mixture fraction
1.000   0.000
[BOUNDARY_INLETTEMPERATURE]             => fuel and oxidizer temperature
300.0   300.0
[BOUNDARY_INLETPRESSURE]                => pressure
1.013250E5
[BOUNDARY_MIXTURECALCULATION]           => Options: EQUIVALENCERATIO, MIXTUREFRACTION, MOLE, MASS, CONC
MIXTUREFRACTION
</details>
<details><summary>Gas mixture</summary>

</details>
<details><summary>Grid</summary>

</details>
<details><summary>Pre-processing</summary>

</details>
<details><summary>Post-processing</summary>

</details>
<details><summary>Others</summary>

</details>
## chemical mechanism

## Lewis number
## Initial guess
