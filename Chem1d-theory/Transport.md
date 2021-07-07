Chem1d can use several models to compute mass and thermal diffusion. 

The species diffusion velocity, ```
math \overrightarrow{V_i}```, is modeled by:
```math 
\begin{equation}
\overrightarrow{V_i}=\frac{1}{X_i\overline{M}}\sum_{j=1}^{N_s}M_jD_{ij}\overrightarrow{d_i}-\frac{D_i^T}{\rho Y_iT}\nabla T
\end{equation}
```

with _{d_j}_
## Multicomponent transport model
The multicomponent transport model (_COMPLEX_) solves the Stefan-Maxwell equations

