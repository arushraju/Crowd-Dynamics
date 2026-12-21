References:



1. Zhang, Zhao \& Qian (2006), J. Sci. Comput. 29(1), 25–56. This is the most important. It is the exact method you implemented, and it answers questions 5, 6 and 8 directly. - \[1]
2. Zhao (2005), Math. Comp. 74(250), 603–627. This is for question 4 and the basic sweeping idea. Its first sections are enough. - \[2]
3. Jiang \& Peng (2000), SIAM J. Sci. Comput. 21(6), 2126–2143. This is for questions 6 and 7, and only the part on the third-order scheme. - \[3]
4. Huang et al (2009)





* **Why does Eq. (26) become the Eikonal equation |∇φ| = c, and what does φ mean physically in my model?** You need one clear sentence linking the route-choice rule to the equation you're actually solving.



"I think this section must be put in the governing equation section since this is about the governing equation since this is not about the algorithm to solve the equation. Rather, it is about the equation itself."



"Agreed. Leave the derivation and the meaning of φ in the governing-equations section. The numerical section only needs one linking sentence, something like: *'At each time we solve the Eikonal equation (ref) for φ; we seek its viscosity solution, which corresponds to pedestrians choosing the minimum-cost route.'* "





* **What is a "viscosity solution," and why is it the right solution for a pedestrian cost potential?** You don't need the theory. You only need to say in plain words why the solution can have kinks, for example where routes around the obstacle meet, and why this kind of solution picks the physically sensible one. - \[4]\[2]



"This question is also explained in the governing equation section. But we could may be explain how did idea of best route choosing is implemented in the algorithm."



"Question 2 then just asks how that idea shows up in the algorithm. It shows up as up-winding: each grid point takes its value from neighbours that are closer to the exit, never from ones farther away."



We can refer to



* **Why sweep instead of marching in pseudo-time to a steady state?** Huang et al. give the argument in one line, and you should be able to restate it in your own words. Also check whether your solver has to re-solve the Eikonal equation at every Runge–Kutta stage or only once per time step, because that is what makes speed matter here. - \[4]



I'll put it differently. The question is why a fast steady-state solver is needed at all, and it has two parts.



Why the Eikonal equation has no time derivative: your model is reactive. At each instant, pedestrians look at the current density and choose the cheapest route from there. So φ is computed with the density frozen at that moment. That's why Eq. (15) is a steady problem even though the full model changes over time.

Why speed matters: you solve it at every Runge–Kutta stage. That means 3 Eikonal solves per time step, multiplied by every time step in your simulation, which is likely thousands of solves. If each one were done by marching in pseudo-time to steady state, it would need many iterations, so this would take up most of the run time. Fast sweeping converges in a few sweeps, so the whole simulation becomes practical.



In your paper this can be two sentences. You already know both facts. I just wanted you to say them explicitly.







* **Why do four alternating sweep directions solve the problem?** What does each sweep capture about how information flows from the exit outward? This is the key idea of fast sweeping. If you can explain it in two sentences, the rest of the section follows. - \[2]





* **What does the local update formula (39) do?** Why are there two cases, one where only one neighbour direction is used and one where both are? Understand the logic: it is a local quadratic solve that respects upwinding. You don't need the derivation. - \[2]\[1]





* **Why is this scheme third order and not fifth order?** Check this one carefully. Your note on page 7 says the i−2 to i+2 indexing makes it fifth order, but the stencil width alone doesn't set the order. Equations (41)–(44) blend a second-order central difference with a second-order one-sided difference, and the nonlinear weight w makes the blend third-order accurate in smooth regions. Find out exactly why, because a reviewer will notice if your paper says "fifth order" here. - \[1]\[3]





* **What do the weights w± and the ratio r± do, and how do they relate to the WENO weights in Eq. (32)?** The paper says they're the same idea written in a different form. You should be able to say what happens to w when the solution has a kink and when it is smooth.





* **Why use the first-order Godunov sweep as the initial guess, and why freeze points within 2h of the exit?** For the freezing rule, connect it to the stencil: a point near the boundary doesn't have i±2 neighbours available.



Fine to use the paper here. But the paper says what it does, not why, so check that you understand the 2h rule before writing it. The third-order update needs values at i±2. Near the exit those neighbours aren't reliable, so those points keep their first-order value.







* **How did I handle walls, the obstacle, and ghost points for φ?** The paper sets φ = 10¹² inside walls. Write down exactly what your MATLAB code does there, including how many ghost layers you use and whether you changed anything when the paper's approach didn't work. Your results depend on this directly, so it belongs in your paper even if it's undocumented elsewhere. - \[1]\[4]



The paper is very vague about the boundary condition and i could be more clear about it. So i could be explicit in my paper about the boundary condition.



That gap is exactly why it belongs in your paper. When the source paper doesn't say how walls, the obstacle and ghost points are handled for φ, your description of what you did is new information. It also directly affects your results, for example the density build-up at the obstacle corners. I'd treat this as one of the most important paragraphs in the section.





* **What convergence criterion did I use, in which norm, and how many sweeps does it typically take?** The paper uses δ = 10⁻⁹ but doesn't name the norm. State your choice and report a typical number of iterations per Eikonal solve.





* How can I show my fast sweeping solver is correct before using it in the full model? For example, test it on an empty domain with constant c, where φ should equal the distance to the exit, or compare it with the first-order Godunov result. A single sentence or small figure showing this supports your results, and your results are your actual contribution.



I think it is note needed to answer this because the paper is not about the numeric and also all the numeric is taken from a paper.



I agree you don't need a separate verification study of fast sweeping. One small suggestion, though. A reviewer will judge your results, and the reason to trust them is that the solver reproduces something known. If you've already reproduced the Huang et al. platform example, such as their Fig. 2 or Fig. 4, one sentence saying so ("our implementation reproduces the results of Huang et al. (2009) for their test case") does the job. It's about whether your results are credible, not about the numerics as a contribution. If you haven't reproduced it, omitting this is reasonable.

