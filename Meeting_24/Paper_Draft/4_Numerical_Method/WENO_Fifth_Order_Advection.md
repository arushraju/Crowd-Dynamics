1\) Reference: Weighted Essentially Non-Oscillatory Scheme, Xu-Dong Liu, Stanley Osher, and Tony Chan (Journal of Computational Physics, 1994).



2\) Reference: Efficient Implementation of Weighted ENO Scheme, Guang-Shan Jiang and Chi-Wang Shu, 1996)



3\) Reference: High Order Weighted Essentially Non-Oscillatory Schemes for Convection Dominated Problem, Chi-Wang Shu, SIAM Revies, 2009



4)Reference: Efficient Implementation of Essentially Non-Oscillatory Shock-Capturing Schemes, II, Chi-Wang Shu and Stanley Osher, 1989





**Why are the WENO Schemes needed for conservative laws?**



In approximation theory, a wider stencil generally yields higher-order interpolation accuracy, provided the underlying function is smooth across that stencil. Traditional finite difference methods rely on fixed stencils, which work well for globally smooth problems but produce spurious oscillations near discontinuities (Gibbs phenomenon). In nonlinear problems with discontinuities, these oscillations can trigger numerical instability. \[1]



Essentially Non-Oscillatory (ENO) schemes are well suited to capturing shocks with sharp, monotone transitions. Point-value ENO schemes paired with total variation diminishing (TVD) Runge-Kutta time discretization—which help reduce computational cost—were developed by \[69] and \[70]. - \[1]



Most applications of ENO and WENO schemes involve solutions with both strong shocks and rich smooth-region structure. Lower-order methods often struggle in such regimes, making high-order, stable approaches like ENO and WENO an attractive and efficient choice. - \[1]



These lecture notes describe the construction, analysis, and application of ENO and WENO schemes for hyperbolic conservation laws and related Hamilton–Jacobi equations. - \[1]



**Why fifth order accuracy was selected? - \[2]**



**Why three stencil are used? - \[1]**



**How the three candidate flux are created? - \[2]**



**How smoothness indicator measure? - \[2]**



**How non-linear weights are preferred over fixed linear weights? - \[1]\[2]**



**Why is the flux spitting necessary? - \[1],\[2]**



**Why lax flux splitting used? - \[4],\[2],\[3]**



**How the methods is extended to two dimension? - \[3]\[2]**

