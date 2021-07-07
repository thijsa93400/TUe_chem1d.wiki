
## General conservation
```math
 \frac{\partial\rho}{\partial t}+\frac{\partial\rho u_k}{\partial x_k} = 0,
```
```math
\frac{\partial\rho Y_i}{\partial t}+\frac{\partial}{\partial x_k}  \left(\rho (u_k  +  \overrightarrow{V}_{i,k}) Y_i\right) = \dot{\omega}_i
```
```math
 \frac{\partial\rho h}{\partial t}+\frac{\partial\rho u_k h_k}{\partial x_k} = \frac{\partial p}{\partial t}-\frac{\partial \vec{q}_k}{\partial x_k} + \frac{\partial}{\partial x_k}\left(\vec{\vec{\tau}}_{ik} u_k\right),
```
```


## Conservation in CHEM1D (flamelet equations)
The governing equations here are only solved along x-direction. 
```math
 \frac{\partial\rho}{\partial t}+\frac{1}{\sigma}\frac{\partial\sigma\rho u}{\partial x} = -\rho K,
```
```math
\frac{\partial\rho Y_i}{\partial t}+\frac{1}{\sigma}\frac{\partial\sigma\rho u Y_i}{\partial x} = -\frac{1}{\sigma}\frac{\partial}{\partial x}\left(\sigma  \overrightarrow{V}_{i} Y_i\right) +\dot{\omega}_i -\rho K Y_i, \qquad \qquad\forall~~i~\in~[1,N_s-1]
```
```math
 \frac{\partial\rho h}{\partial t}+\frac{1}{\sigma}\frac{\partial\sigma\rho u h}{\partial x} = \frac{1}{\sigma}\frac{\partial}{\partial x}(\sigma\frac{\lambda}{C_p}\frac{\partial h}{\partial x}) +\frac{1}{\sigma}\frac{\lambda}{C_p}\sum_{i=1}^{N_s}\left(\frac{1}{Le_i}-1\right)h_i\frac{\partial \sigma Y_i}{\partial x} -\rho K h,
```
```math
 \frac{\partial\rho K}{\partial t}+\frac{1}{\sigma}\frac{\partial\sigma\rho u K}{\partial x} = \frac{1}{\sigma}\frac{\partial}{\partial x}\left(\mu\frac{\partial \sigma K}{\partial x}\right)+ \rho_{ox}a^2 -\rho K^2.
```
$`\sigma=-\exp{(\kappa x)}`$, where $`\kappa`$ is curvature. $`\rho D_{im} = \lambda/c_p Le_i`$.