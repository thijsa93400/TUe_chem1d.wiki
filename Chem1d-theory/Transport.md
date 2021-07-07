# Mass diffusion

For calculating transport properties, different models are available: multicomponent, mixture averaged and constant Lewis numbers. Chem1d also has the option to use a combination of the mixture averaged model and the constant Lewis numbers model. In Chem1d, the transport model can be defined using the option ```[MODEL_TRANSPORT]```.

## Multicomponent transport model
The species diffusion velocity $`\overrightarrow{V_i}`$ is modeled by:
```math 
\begin{equation}
\overrightarrow{V_i}=\frac{1}{X_i\overline{M}}\sum_{j=1}^{N_s}M_j\mathcal{D}_{ij}\overrightarrow{d_i}-\frac{D_i^T}{\rho Y_iT}\nabla T
\end{equation}
```

with:
```math 
\begin{equation}
\overrightarrow{d_j}=\nabla X_j+\left ( X_j - Y_j \right )\frac{1}{p}\nabla p = \nabla X_j+ X_j \left ( 1 - \frac{M_j}{\overline{M}} \right )\nabla~\textup{ln}~p
\end{equation}
```

Equations (1) and (2) show that diffusion of mass is caused by a by concentration gradients, temperature gradients and pressure gradients. The second term is the second-order Soret diffusion in the presence of a temperature gradient. 

Since the pressure gradients are very small in low-Mach number flames, the last term in Eq. (2) is usually neglected. 

The multicomponent transport model (_COMPLEX_) computes the diffusion coefficients $`\mathcal{D}_{ij}`$ and $`D_{i}^{T}`$ using the Stefan-Maxwell equation: 
```math 
\begin{equation}
\nabla X_i = \sum_{j=1}^{N_s}\frac{X_iX_j}{\mathcal{D}_{ij}}\left ( \overrightarrow{V_j} - \overrightarrow{V_i}\right )+ ...
\end{equation}
```
where $`\mathcal{D}_{ij}`$ are the binary diffusion coefficients and $`D_{i}^{T}`$ is the thermal diffusion coefficient.

Solving the Stefan-Maxwell equations to find the diffusion fluxes is computationally expensive. Therefore, other approximations have been proposed.

## Mixture averaged transport model
The mixture averaged transport model (_MIXTUREAVERAGED_) employs the trace-species approximation diffusion fluxes:
```math 
\begin{equation}
\overrightarrow{V_i}=-\frac{D_{im}}{X_i}\nabla X_i
\end{equation}
```
The mixture-averaged diffusion coefficient $`D_{im}`$ describes the diffusivity of the species in the mixture and is given by:
```math 
\begin{equation}
D_{im}=\frac{\left ( 1-Y_i \right )}{\sum_{j\neq 1}^{N}\frac{X_j}{\mathcal{D}_{ij}}}
\end{equation}
```

The mixture conductivity $`\lambda`$ is computed using the semi-empirical formula of Mathur:
```math 
\begin{equation}
\lambda = \frac{1}{2}\left [ \sum_{i=1}^{N}X_i\lambda_i + \left ( \sum_{i=1}^{N}\frac{Xi}{\lambda_i} \right )^{-1} \right ]
\end{equation}
```

The mixture viscosity $`\eta`$ is computed with the approximate expression of Wilke:
```math 
\begin{equation}
\eta = \sum_{i=1}^{N_s}\frac{\eta_i}{1+X_i^{-1}\sum_{j=1,j\neq i}^{N_s}X_j\Phi_{ij}}
\end{equation}
```

where
```math 
\begin{equation}
\Phi_{ij}=\frac{1}{\sqrt{8}}\left ( 1+\frac{M_i}{M_j} \right )^{-1/2}\left [ 1+\left (  \frac{\eta_i}{\eta_j}\right )^{1/2}\left ( \frac{M_j}{M_i} \right )^{1/4} \right ]^2
\end{equation}
```

## Constant Lewis numbers
A further simplification of the transport model can be realized by using a constant Lewis number
approximation (_LEWIS_). The mass diffusion is then given by:
```math 
\begin{equation}
V_i = -\frac{D_{im}}{Y_i}\nabla Y_i
\end{equation}
```

with 
```math 
\begin{equation}
D_{im} = \frac{\lambda}{\rho Le_i c_p}
\end{equation}
```

This makes the calculation of the binary diffusion coefficients unnecessary. 

The Lewis numbers are computed using the local Fickian diffusion flux $`J_i^F`$, as follows: 
```math 
\begin{equation}
Le_i = -\frac{\nabla Y_i}{J_i^F}\frac{\lambda}{c_p}
\end{equation}
```
In Eq. (11), $`Le_i`$ varies spatially. The spatial average of the local $`Le_i`$ weighted with the diffusion flux gives the constant Lewis numbers. 

The computation of the species conductivity and viscosity is avoided by using the following functions:
```math 
\begin{equation}
\frac{\lambda}{c_p}= A_1\left ( \frac{T}{T_0} \right )^{b_1}
\end{equation}
```
```math 
\begin{equation}
\frac{\eta}{c_p}= A_2\left ( \frac{T}{T_0} \right )^{b_2}
\end{equation}
```
which are fitted to values computed with more accurate models discussed previously (this can be done with the postprocessing script named _fittransport.m_). The values of the conductivity and viscosity coefficients can be changed in Chem1d using the option ```[LEWIS_LAMBDACP]``` and ```[LEWIS_ETACP]```, respectively.

## Mixture averaged and constant Lewis numbers combined
Chem1d has the option to combine the mixture averaged model with the constant Lewis numbers model (_MIXLEWIS_). This option uses the mixture averaged approach to compute the mixture conductivity and viscosity, according to Equations (6) and (7) and the Fickian diffusion flux to compute the diffusion coefficient, according to Equations (10) and (11). 

# Heat flux

The heat flux is modeled by:
```math 
\begin{equation}
\vec{q} = - \lambda\nabla T + \sum_{i=1}^{N_s}h_i\rho Y_i \vec{V}_i-RT\sum_{i=1}^{N}\frac{D_i^T}{X_iM_i}\vec{d}_j
\end{equation}
```
The first term in Eq. (14) represents the well-known conduction heat transfer in the presence of a temperature gradient. The second term accounts for the heat flux through mass diffusion due to the different heat content of the various species. When the specific heats of all species are the same, this term is zero. The last term is the second-order heat flux due to the diffusion of mass, the Dufour effect.

# Viscous forces
In counterflow flames, it is important to take into account viscous forces. 

The stress tensor $`\vec{\vec{\tau}}`$ is modeled the same as for a single-component Newtonian fluid.

```math
\begin{equation}
\vec{\vec{\tau}}=-\eta\left [ \left ( \nabla\vec{v} \right )+\left ( \nabla\vec{v} \right )^T \right ]+\left ( \frac{2}{3}\eta-\kappa \right )\left ( \nabla\cdot \vec{v} \right )\vec{\vec{I}}
\end{equation}
```

with $`\eta`$ the dynamic viscosity of the mixture. The bulk viscosity coefficient $`\kappa`$ is neglected. 