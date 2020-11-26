# Introduction to Chem1d
Chem1d is a code for the numerical simulation of one-dimensional laminar flames.
It solves the combustion equations including detailed models for chemistry and transport.
Detailed reaction mechanisms complying with the CHEMKIN standard can be used.
Different configurations, such as freely propagating premixed flames, counterflow (diffusion) flames, burner stabilized flames, spherical flames in open and closed domains, are implemented.
Both steady and unsteady flames can be simulated.
CHEM1D can be used for instance to compute
- The structure of laminar flames
- The dynamics of laminar flames
- Emissions (NOx, CO, UHC, …)
- Burning velocity
- Ignition delay time

In Chem1d the conservation equations are discretized by using a second order finite volume approach.
Time integration is performed with a second order backwards differencing scheme.
The modified Newton solver is dedicated to deal with the very stiff system arising from the many time scales present in detailed chemistry models.

Chem1d is used intensively in the research performed at the Eindhoven University of Technology.
Especially, in studies on flamelet-based reduction methods like FGM, it plays a central role.
Since several years, a license to use the code is offered.
Currently, CHEM1D is used by almost twenty academic and industrial research groups within Europe.

Overview of the wiki:
- [Build chem1d from source](/Installing Chem1d/Building-Chem1d.md)
- [Build option for chem1d](/Installing Chem1d/Build-options.md)
- [Input files of chem1d](/Chem1d input/Main.md)
