
## General conservation
```math
 \frac{\partial\rho}{\partial t}+\frac{\partial\rho u_i}{\partial x_i} = 0,
```
```math
\frac{\partial\rho Y_k}{\partial t}+\frac{\partial\rho u_i Y_k}{\partial x_i} = \frac{\partial}{\partial x_i} \left( \rho\overrightarrow{V}_{k,i} Y_k\right) +\dot{\omega}_k
```


## Conservation in CHEM1D (flamelet equations)
The governing equations here are only solved along x-direction. 
```math
 \frac{\partial\rho}{\partial t}+\frac{1}{\sigma}\frac{\partial\sigma\rho u}{\partial x} = -\rho K,
```
```math
\frac{\partial\rho Y_k}{\partial t}+\frac{1}{\sigma}\frac{\partial\sigma\rho u Y_k}{\partial x} = \frac{1}{\sigma}\frac{\partial}{\partial x}\left(\sigma \frac{\lambda}{c_p Le_k} \frac{\partial Y_k}{\partial x}\right) +\dot{\omega}_k -\rho K Y_k, \qquad \qquad\forall~~k~\in~[1,N_s-1]
```
```math
 \frac{\partial\rho h}{\partial t}+\frac{1}{\sigma}\frac{\partial\sigma\rho u h}{\partial x} = \frac{1}{\sigma}\frac{\partial}{\partial x}(\sigma\frac{\lambda}{C_p}\frac{\partial h}{\partial x}) +\frac{1}{\sigma}\frac{\lambda}{C_p}\sum_{k=1}^{N_s}\left(\frac{1}{Le_k}-1\right)h_k\frac{\partial \sigma Y_k}{\partial x} -\rho K h,
```
```math
 \frac{\partial\rho K}{\partial t}+\frac{1}{\sigma}\frac{\partial\sigma\rho u K}{\partial x} = \frac{1}{\sigma}\frac{\partial}{\partial x}\left(\mu\frac{\partial \sigma K}{\partial x}\right)+ \rho_{ox}a^2 -\rho K^2.
```
$`\sigma=-\exp{(\kappa x)}`$, where $`\kappa`$ is curvature. $`\rho D_{im} = \lambda/c_p Le_k`$.