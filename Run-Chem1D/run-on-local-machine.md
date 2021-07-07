Any Chem1d simulation requires the following input files

[[_TOC_]]

To run chem1d, first make sure all the required files are set and present in the working directory. In you command prompt, change the current directory to where the input files are located 
```shell
chem1d@workstation:~$ cd /path/to/working/directory
``` 
and type 
```shell
chem1d@workstation:/path/to/working/directory$ ./chem1d
``` 
to run the simulation. If your system complains chem1d is not found, then type 
```shell
chem1d@workstation:/path/to/working/directory$ path/to/chem1d/binary
``` 
where `path/to/chem1d/binary` is the directory that your chem1d is installed. For installation of chem1d, please visit [Installing Chem1d](../Installing-Chem1d/Building-Chem1d). If you want to save the effort of typing path once and for all, add an `alias` in the bashrc file by
```shell
chem1d@workstation:/path/to/working/directory$ nano ~/.bashrc
```
add this line to your bashrc file.
```
alias chem1d='path/to/chem1d/binary'
```
save the bashrc file and then in your command prompt enter
```shell
chem1d@workstation:/path/to/working/directory$ source ~/.bashrc
```
Now you can type 
```shell
chem1d@workstation:/path/to/working/directory$ chem1d
``` 
to directly evoke the chem1d program.

When the simulation start, you will see the log message in the command prompt. You can suppress the output by adding a & symbol 
```shell
chem1d@workstation:/path/to/working/directory$ chem1d &
```
This command will run chem1d in the background. The log message will automatically be stored in the `chem1d.log`.

# Compulsory
## defaults.csf<a name="defaults"></a>
[defaults.csf](#defaults) contains all the default input settings for the simulation. Users are not advised to change settings here. Instead, adapt settings in [settings.csf](#settings) is a better choice. \
The options in defualts.csf are: 
<details><summary>Solver</summary>

[SOLVER_CONVERGENCE]: convergence criteria.

[SOLVER_MAXIMUMITERATIONS]: if the convergence criteria are not met, the solver will stop after this number of iterations.

[SOLVER_DIFFERENTIALSCHEME]: numerical scheme for the derivatives.

[SOLVER_TIMEINTERGRATION]: integration scheme for time derivatives.

</details>
<details><summary>Models</summary>

[MODEL_FLAMETYPE]: physical configuration of flames, for more detail please visit [Burner stabilized flames](../Chem1d-flames-types/Burner-stabilized-flames), [Counterflow flame](../Chem1d-flames-types/Counterflow-flame), [Freely propagating premixed adiabatic flames](../Chem1d-flames-types/Freely-propagating-premixed-adiabatic-flames), or [Plugflow](../Chem1d-flames-types/Plugflow).

[MODEL_SIMULATIONTYPE]: steady or unsteady flames. Transient simulation uses TIMEDEPENDENT; steady-state simulation uses STATIONARY.

[MODEL_TRANSPORT]: species transport model, for more detail please visit [Transport](../Chem1d-theory/Transport)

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

## settings.csf<a name="settings"></a>
The entries of settings are the same as that in [defaults.csf](#defaults). The settings will be overwritten if specified. Usually, the frequent use settings can be changed here. For example, 
- [MODEL_SIMULATIONTYPE]
- [GRID_LEFTBOUNDARY]
- [GRID_RIGHTBOUNDARY] 
- [GASMIXTURE_FUELCOMPOSITION]
- [BOUNDARY_INLETTEMPERATURE] 
- [STRAINANDCURVATURE_STRAIN]
- [MODEL_CHEMISTRY]

## Chemical mechanism
The chemical mechanism file contains information about species and the coefficients to calculate reactions rate, thermophysical properties, and transport properties.
The mechanism file should be converted using [Trot](https://gitlab.tue.nl/van-oijen/chem1d/-/wikis/tools/Trot) first. Chem1d does not support the native Chemkin format.
## Lewis number
In chem1d, diffusion of species is by default modeled by using mixture-averaged diffusion
coefficients. We want to know what the effect is of assuming constant Lewis numbers. In
order to do that we first have to determine the Lewis numbers. This is done by the code. It
fits constant values to the mixture-averaged ones, which vary with x. Run chem1d with the
output option LEWIS at [POSTPROCESSING OUTPUTFILES] in [defaults.csf](#defaults) turned ON. A file
lewis.dat will be written which contains the Lewis numbers. 

Now we can use these Lewis numbers by changing the transport model option [MODEL
TRANSPORT] to LEWIS. Make sure that the name of the Lewis number file is set correctly
to lewis.dat at [LEWIS TRANSPORTFILE]. 

In many theoretical and numerical models, unity Lewis numbers are assumed (Lei = 1 for
all i). The Lewis numbers can be set to one for certain species by simply removing them from the
Lewis number file. If chem1d doesn’t find a species name in that file, it assumes a unity Lewis
number for that species. So, if you create an empty Lewis number file, the Lewis numbers of
all species will be set to one.
# Optional
## Initial solution
This file will be the initial condition in an unsteady case, and it will be the initial guess for a steady case. 
if no file is provided, chem1d creates a uniform initial solution itself.

[PREPROCESSING_STARTSOLUTIONFILE] 
in the [setting.csf](#settings), this entry should be changed to the name of the initial solution file we use.
