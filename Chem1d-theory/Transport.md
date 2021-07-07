Chem1d can use several models to compute mass and thermal diffusion. 

The species diffusion velocity is modeled by:
```math 
\begin{equation}
\overrightarrow{V_i}=\frac{1}{X_i\overline{M}}\sum_{j=1}^{N_s}M_jD_{ij}\overrightarrow{d_i}-\frac{D_i^T}{\rho Y_iT}\nabla T
\end{equation}
```

with:
```math 
\begin{equation}
\overrightarrow{d_j}=\nabla X_j+\left ( X_j - Y_j \right )\frac{1}{p}\nabla p = \nabla X_j+ X_j \left ( 1 - \frac{M_j}{\overline{M}} \right )\nabla~\textup{ln}~p
\end{equation}
```

The first term of Eq. (1) (REFERENCE MISSING) shows that diffusion of mass is caused by a concentration gradient and a pressure gradient. The second term is the second-order Soret diffusion in the presence of a temperature gradient. 

Since the pressure gradients are very small in low-Mach number flames, the last term in Eq. (2) (REFERENCE MISSING) is usually neglected. 

## Multicomponent transport model
The multicomponent transport model (_COMPLEX_) computes the diffusion coefficients D_{ij} and D_{i}^{T} using the Stefan-Maxwell equation: 
```math 
\begin{equation}
\nabla X_i = \sum_{j=1}^{N_s}\frac{X_iX_j}{\mathcal{D}_{ij}}\left ( \overrightarrow{V_j} - \overrightarrow{V_i}\right )+ ...
\end{equation}
```
where $\mathrm{\mathcal{D}_{ij}}$ are the binary diffusion coefficients.
