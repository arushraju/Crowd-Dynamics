**Reference:**

1\. Shu (1998) lecture notes. One source that covers Q1, Q4 and Q5.

2\. Gottlieb, Shu \& Tadmor (2001). Covers Q2, Q3 and Q4, and gives you the SSP name.

3\. Shu \& Osher (1988). The paper you'll cite for Eq. (46).

4\. Gottlieb \& Shu (1998) and Carpenter et al. (1995). Only for the specific points above.





**What does "semi-discrete" mean, and how does Eq. (30) become a system of ODEs, dρ/dt = L(ρ)?** This is the link from your WENO section. Space is discretised first, which leaves an ODE in time at every grid point, and the Runge–Kutta method solves that ODE. One or two sentences in your paper.





**What does "TVD" mean, and why does it matter for a density field with shocks?** Answer this in pedestrian terms: the time stepping must not create new wiggles near the queues in front of the obstacle, and density should not go negative or above ρ\_max. Note that newer literature usually calls this method SSP-RK3 (strong-stability-preserving). Reviewers may know it by that name, so it's worth knowing both.





**Why does writing the method as a convex combination of three forward Euler steps (Eq. 46) give this property?** You asked about convex combinations earlier, so you're close. The key idea is that if one Euler step is stable, a weighted average of Euler steps with positive weights is stable too.





**Why third order in time when the spatial scheme is fifth order? Is the mismatch a problem?** You should be able to say why this pairing is standard and why the time error doesn't dominate at the time step you use.





**How did I choose Δt? Did I use a CFL condition, with what CFL number, and is Δt fixed or adaptive?** Huang et al. give α in Eq. (37) but never state their CFL number or Δt. Your solver must use some value, so state it. Anyone trying to reproduce your results will need it.





**What exactly happens inside each Runge–Kutta stage?** You said you recompute the cost, solve the Eikonal equation and compute the flux at every stage. Huang et al.'s 5-step procedure is written for a single Euler step, so spell out that you repeat it for each of the three stages, using the intermediate density each time.





**At what time do I evaluate the time-varying inflow demand in each stage?** The stages correspond to times t, t+Δt and t+Δt/2. Did your code use the stage time or just t\_n for the inflow boundary? This is easy to miss, and it slightly affects accuracy when the demand changes in time.

