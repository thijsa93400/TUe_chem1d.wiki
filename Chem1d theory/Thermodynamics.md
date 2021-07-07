# Thermodynamic properties of gas mixtures
The specific heats at constant volume $`(c_v)`$ or at constant pressure $`(c_p)`$ of a gas mixture can be computed according to:
```math
c_v = \frac{\delta e}{\delta T}\sum^{Ns}_{i=1}c_{v,i}Y_i
```
```math
c_p = \frac{\delta h}{\delta T}= \sum^{N_s}_{i=1}c_{p,i}Y_i = c_v + (\frac{R}{M})
in which $`c_{v,i}`$ and $`c_{p,i}`$ denote the specific heats of individual species and $`R`$ denotes the universal gas constant ($`\approx`$ 8.3145 [J/mole/K]). These specific heats only depend on temperature (dependencies on other parameters such as pressure can generally be neglected). The total enthalpy (chemical + thermal) is defined by:
```math
h = \sum^{N_s}_{i=1}[h^0_i + \intc_{p,i}dT]Y_i
in which the first term on the RHS $`(h^0_i)`$ denotes the reference enthalpy of species $`i`$ and the second term on the RHS denotes the thermal contribution tot the total enthalpy. Entropy is of interest when CE and reverse rtes of chemical reactions are to be computed, and is defined as:
```math
s = \sum^{N_s}_{i=1}[s^0_i + \int \frac{c_{p,i}}{T}dT]Y_i - Rln\frac{p}{p^0} =  \sum^{N_s}_{i=1}s_iY_i-(\frac{R}{M})ln\frac{p}{p^0}
```
The last term on the RHS is based on thermodynamics stating that entropy changes with a change in pressure: $`s_i`$ is defined at ambient pressure (= 101325[Pa]), and needs to be corrected for other pressures. It is common practice to use polynomial approximations for $`c_{v,i}`$, $`c_{p,i}`$, $`h_i`$ and $`s_i`$. Several polynomial definitions exist (amongst which the 7-coefficient and 9 coefficient NASA polynomials). In CHEM1D the 7-coefficient polynomial is used to reconstruct specific heats and (total) enthalpy of a single-species gas. For completeness, the 9-coefficient polynomials will also be presented.

# NASA 7-coefficient polynomials
For the specific heat at constant
