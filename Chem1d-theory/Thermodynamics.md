# Thermodynamic properties of gas mixtures
The specific heats at constant volume $`(c_v)`$ or at constant pressure $`(c_p)`$ of a gas mixture can be computed according to:
```math
\begin{equation}
c_v = \frac{\partial e}{\partial T}|_{V}\sum^{Ns}_{i=1}c_{v,i}Y_i
\end{equation}
```
```math
\begin{equation}
c_p = \frac{\partial h}{\partial T}|_P = \sum^{N_s}_{i=1}c_{p,i}Y_i = c_v + (\frac{R}{M})
\end{equation}
```
in which $`c_{v,i}`$ and $`c_{p,i}`$ denote the specific heats of individual species and $`R`$ denotes the universal gas constant ($`\approx`$ 8.3145 [J/mole/K]). These specific heats only depend on temperature (dependencies on other parameters such as pressure can generally be neglected). The total enthalpy (chemical + thermal) is defined by:

```math
\begin{equation}
h = \sum^{N_s}_{i=1}[h^0_i + \int c_{p,i}dT]Y_i
\end{equation}
```
in which the first term on the RHS $`(h^0_i)`$ denotes the reference enthalpy of species $`i`$ and the second term on the RHS denotes the thermal contribution tot the total enthalpy. Entropy is of interest when CE and reverse rates of chemical reactions are to be computed, and is defined as:

```math
\begin{equation}
s = \sum^{N_s}_{i=1}[s^0_i + \int \frac{c_{p,i}}{T}dT]Y_i - Rln\frac{p}{p^0} =  \sum^{N_s}_{i=1}s_iY_i-(\frac{R}{M})ln\frac{p}{p^0}
\end{equation}
```
The last term on the RHS is based on thermodynamics stating that entropy changes with a change in pressure: $`s_i`$ is defined at ambient pressure (= 101325 [Pa]), and needs to be corrected for other pressures. It is common practice to use polynomial approximations for $`c_{v,i}`$, $`c_{p,i}`$, $`h_i`$ and $`s_i`$. Several polynomial definitions exist (amongst which the 7-coefficient and 9 coefficient NASA polynomials). In combustion engineering the 7-coefficient NASA [McBride1993](https://shepherd.caltech.edu/EDL/PublicResources/sdt/refs/NASA-TM-4513.pdf) polynomial is most commonly used to reconstruct specific heats and (total) enthalpy of a single-species gas. Also in CHEM1D the NASA 7-coefficient polynomials are used. For completeness, the 9-coefficient polynomials will also be presented.

# NASA 7-coefficient polynomials
For the specific heat at constant volume ($`c_{v,i}`$) the following polynomial is to be used:
```math
\begin{equation}
c_{v,i} \frac{M_i}{R} = [(a_{1,i}-1) + a_{2,i}T + a_{3,i}T^2 + a_{4,i}T^3 + a_{5,i}T^4]
\end{equation}
```
For the specific heat at constant pressure ($`c_{p,i}`$) the following polynomial is to be used:
```math
\begin{equation}
c_{p,i}\frac{M_i}{R} = [a_{1,i} + a_{2,i}T + a_{3,i}T^2 + a_{4,i}T^3 + a_{5,i}T^4]
\end{equation}
```
Total enthalpy is constructed by the following polynomial, in which the integrated form of equation (6) can be seen:
```math
\begin{equation}
h_i\frac{M_i}{RT} = [a_{1,i} + \frac{a_{2,i}}{2}T + \frac{a_{3,i}}{3}T^2 + \frac{a_{4,i}}{4}T^3 + \frac{a_{5,i}}{5}T^4 + a_{6,i}]
\end{equation}
```
Finally, entropy is computed using expression:
```math
\begin{equation}
s_i\frac{M_i}{R} = [a_{1,i}\mathrm{ln}T + a_{2,i}T + \frac{a_{3,i}}{2}T^2 + \frac{a_{4,i}}{3}T^3 + \frac{a_{5,i}}{4}T^4 + a_{7,i}]
\end{equation}
```
in which definition (4) combined with equation 6 is can be distinguished. $`a_1`$ to $`a_7`$ are supplied for individual species in NASA Thermodynamic files. The first 7 numbers starting on the second line of each species entry (five of the second line and the first two of the third line) are the seven coefficients ($`a_1`$ through $`a_7`$, respectively) for the high-temperature range (typically above 1000 K, the upper boundary is specified on the first line of the species entry). The following seven numbers are the coefficients for the low-temperature range (typically below 1000 K, the lower boundary is specified on the first line of the species entry).

# NASA 9-coefficient polynomials
To improve the accuracy of the 7-coefficient polynomials, McBride et al. [McBride2002](https://ntrs.nasa.gov/citations/20020085330) proposed an extension of the 7-coefficient polynomial parameterization, as well as supporting an arbitrary number of temperature regions instead of only a high-temperature and low-temperature range. For $`c_{v,i}`$ the updated 9-coefficient polynomial reads:
```math
\begin{equation}
c_{v,i}\frac{M_i}{R} = [a_{1,i}T^{-2} + a_{2,i}T^{-1} + (a_{3,i}-1) + a_{4,i}T + a_{5,i}T^2 + a_{6,i}T^3 + a_{7,i}T^4]
\end{equation}
```
and, analogue to the 7-coefficient polynomials, for $`c_{p,i}`$ the updated polynomial reads:
```math
\begin{equation}
c_{p,i}\frac{M_i}{R} = [a_{1,i}T^{-2} + a_{2,i}T^{-1} + a_{3,i} + a_{4,i}T + a_{5,i}T^2 + a_{6,i}T^3 + a_{7,i}T^4]
\end{equation}
```
The total enthalpy is now computed by the following (improved) polynomial:
```math
\begin{equation}
h_i\frac{M_i}{RT} = [-a_{1,i}T^{-2} + a_{2,i}T^{-1}\mathrm{ln}T + a_{3,i} + \frac{a_{4,i}}{2}T + \frac{a_{5,i}}{3}T^2 + \frac{a_{6,i}}{4}T^3 + \frac{a_{7,i}}{5}T^4 + a_{8,i}]
\end{equation}
```
Finally, entropy is now computed according to:
```math
\begin{equation}
s_i\frac{M_i}{R} = [-\frac{a_{1,i}}{2}T^{-2} - a_{2,i}T^{-1} + a_{3,i}\mathrm{ln}T + a_{4,i}T + \frac{a_{5,i}}{2}T^2 + \frac{a_{6,i}}{3}T^3 + \frac{a_{7,i}}{4}T^4 + a_{9,i}]
\end{equation}
```
In NASA thermodynamic files for 9-coefficient polynomials, the first number on the second line of each species entry indicates the number of temperature intervals. On the third line of each species entry the first temperature interval starts, defined by a lower temperature (first entry on this line) and an upper temperature (second entry on this line); line four and five contain the nine coefficients ($`a_1`$ through $`a_9`$, respectively). Subsequent blocks of three lines define additional temperature intervals. 
