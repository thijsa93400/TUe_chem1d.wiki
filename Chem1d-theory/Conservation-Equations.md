
# Governinhg equations
## General 

## Flamelet equations
The governing equations here are only solved along x-direction. 
```math
 \frac{\partial\rho}{\partial t}+\frac{1}{\sigma}\frac{\partial\sigma\rho u}{\partial x} = -\rho K,
```
```math
\frac{\partial\rho Y_k}{\partial t}+\frac{1}{\sigma}\frac{\partial\sigma\rho u Y_k}{\partial x} = \frac{1}{\sigma}\frac{\partial}{\partial x}(\sigma\rho \frac{\lambda}{Le_i} \frac{\partial Y_k}{\partial x}) +\dot{\omega}_k -\rho K Y_k,
```
```math
 \frac{\partial\rho h}{\partial t}+\frac{1}{\sigma}\frac{\partial\sigma\rho u h}{\partial x} = \frac{1}{\sigma}\frac{\partial}{\partial x}(\sigma\frac{\lambda}{C_p}\frac{\partial h}{\partial x}) +\frac{1}{\sigma}\frac{\lambda}{C_p}\sum_{i=1}^{N_s}(\frac{1}{Le_i}-1)h_i\frac{\partial \sigma Y_i}{\partial x} -\rho K h,
```
```math
 \frac{\partial\rho K}{\partial t}+\frac{1}{\sigma}\frac{\partial\sigma\rho u K}{\partial x} = \frac{1}{\sigma}\frac{\partial}{\partial x}(\mu\frac{\partial \sigma K}{\partial x})+ \rho_{ox}a^2 -\rho K^2.
```
$`\rho D_{im} = \lambda/c_p Le_i`$