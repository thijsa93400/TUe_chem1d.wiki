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

</details>
<details><summary>Boundary</summary>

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
