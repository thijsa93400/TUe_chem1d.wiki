# Thermodynamic properties of gas mixtures
The specific heats at constant volume $`(c_v)`$ or at constant pressure $`(c_p)`$ of a gas mixture can be computed according to:
```math
c_v = \frac{\delta e}{\delta T}\sum^{Ns}_{i=1}c_{v,i}Y_i
```
```math
c_p = \frac{\delta h}{\delta T}= \sum^{N_s}_{i=1}c_{p,i}Y_i = c_v + (\frac{R}{M})
```
in which $`c_{v,i}`$ and $`c_{p,i}`$ denote the specific heats of individual species and $`R`$ denotes the universal gas constant ($`\approx`$ 8.3145 [J/mole/K]). These specific heats only depend on temperature (dependencies on other parameters such as pressure can generally be neglected). The total enthalpy (chemical + thermal) is defined by:

```math
h = \sum^{N_s}_{i=1}[h^0_i + \int c_{p,i}dT]Y_i
```
in which the first term on the RHS $`(h^0_i)`$ denotes the reference enthalpy of species $`i`$ and the second term on the RHS denotes the thermal contribution tot the total enthalpy. Entropy is of interest when CE and reverse rates of chemical reactions are to be computed, and is defined as:

```math
s = \sum^{N_s}_{i=1}[s^0_i + \int \frac{c_{p,i}}{T}dT]Y_i - R\mathrm{ln}\frac{p}{p^0} =  \sum^{N_s}_{i=1}s_iY_i-(\frac{R}{M})\mathrm{ln}\frac{p}{p^0}
```
The last term on the RHS is based on thermodynamics stating that entropy changes with a change in pressure: $`s_i`$ is defined at ambient pressure (= 101325 [Pa]), and needs to be corrected for other pressures. It is common practice to use polynomial approximations for $`c_{v,i}`$, $`c_{p,i}`$, $`h_i`$ and $`s_i`$. Several polynomial definitions exist (amongst which the 7-coefficient and 9 coefficient NASA polynomials). In CHEM1D the 7-coefficient polynomial is used to reconstruct specific heats and (total) enthalpy of a single-species gas. For completeness, the 9-coefficient polynomials will also be presented.

# NASA 7-coefficient polynomials
For the specific heat at constant volume ($`c_{v,i}`$) the following polynomial is to be used:
```math
c_{v,i} = (\frac{R}{M_i})[(a_{1,i}-1) + a_{2,i}T + a_{3,i}T^2 + a_{4,i}T^3 + a_{5,i}T^4]
```
For the specific heat at constant pressure ($`c_{p,i}`$) the following polynomial is to be used:
```math
c_{p,i} = (\frac{R}{M_i})[a_{1,i} + a_{2,i}T + a_{3,i}T^2 + a_{4,i}T^3 + a_{5,i}T^4]
```
Total enthalpy is constructed by the following polynomial, in which the
```math
h_i = (\frac{R}{M_i})[a_{1,i}T + \frac{a_{2,i}}{2}T^2 + \frac{a_{3,i}}{3}T^3 + \frac{a_{4,i}}{4}T^4 + \frac{a_{5,i}}{5}T^5 + a_{6,i}]
```
Finally, entropy is computed using expression: 
```math
\begin{equation}
s_i = (\frac{R}{M_i})[a_{1,i}\mathrm{ln}T + a_{2,i}T + \frac{a_{3,i}}{2}T^2 + \frac{a_{4,i}}{3}T^3 + \frac{a_{5,i}}{4}T^4 + a_{7,i}]
\end{equation} 
```
