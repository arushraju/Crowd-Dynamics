##### **3. Governing equations**



* The governing equations used in this work are those of the continuum model of Hughes (2002), in the form reformulated by Huang et al. (2009), for a two-dimensional walking domain Ω. 



* A crowd type is defined by its destination and behavioural characteristics (Hughes 2002). In a single-type crowd, all pedestrians share both. In a multi-type crowd, groups differ in destination, walking characteristics or both. The governing equations are accordingly stated in two parts: first for the single-type crowd and then for the multi-type crowd.







###### **3.1 Definitions and notation**



Symbol        | Meaning                                                  | Unit

x = (x, y), t | Position and time                                        | m, s

Ω             | Walking domain                                           | –

Γi            | Inflow boundary                                          | –

Γe            | Exit (destination) boundary                              | –

Γw            | Wall (solid) boundary                                    | –

qin           | Inflow demand across Γi                                  | ped/(m·s)

ρ(x, t)       | Crowd density                                            | ped/m²

ρmax          | Jam density, at which walking speed vanishes             | ped/m²

vmax          | Free-flow speed, as density tends to zero                | m/s

f(ρ)          | Walking speed                                            | m/s

v = (vx, vy)  | Velocity vector                                          | m/s

F = ρv        | Flux vector                                              | ped/(m·s)

φ(x, t)       | Potential: minimum instantaneous cost to the destination | s

e             | Unit vector in the direction of motion                   | –

g(ρ)          | Discomfort cost per unit distance                        | s/m

c(ρ)          | Total walking cost per unit distance                     | s/m





###### **3.2 Single-type crowd**



* The model based on three behavioural hypotheses and one conservation law. The grouping below is adopted for this work.



**Hypothesis 1: Speed–density relation**



* The walking speed is determined solely by the surrounding density and the behavioural characteristics of the pedestrians (Hughes, 2002). 
* Hughes notes that no universally accepted form of this relation exists, since the psychological state of pedestrians and the condition of the ground both matter. Here the linear relation of Greenshields (1934), originally proposed for vehicular traffic, is adopted:



* \[ f(\\rho) = v\_{max}\\left(1-\\frac{\\rho}{\\rho\_{max}}\\right), \\qquad 0 \\le \\rho \\le \\rho\_{max} \\tag{1} ]



* Following Huang et al. (2009), vmax = 2 m/s and ρmax = 10 ped/m² is used throughout the paper.



**Hypothesis 2: Direction of motion**



* Pedestrians of one type share a common assessment of the cost still to be incurred to reach their destination, expressed by a potential φ (Hughes, 2002). Each pedestrian moves so as to reduce this potential as quickly as possible, that is, perpendicular to the contours of constant φ and towards lower values:



* \[ \\mathbf{v}=(v\_x,v\_y)=f(\\rho)\\,\\mathbf{e}, \\qquad \\mathbf{e}=-\\frac{\\nabla\\phi}{\\lVert\\nabla\\phi\\rVert} \\tag{2} ]



* The walking speed is isotropic: f(ρ) does not depend on the heading, and the potential alone sets the direction (Huang et al 2009). The whole facility is assumed to be visible to the taller pedestrians, and shorter pedestrians take their direction from them.



**Hypothesis 3: Potential, speed and discomfort**



* The potential depends on the location of the destination and on the current density distribution. The destination supplies the boundary condition on φ. The density determines the walking speed and the discomfort, which together set the local cost and hence the magnitude of ∇φ throughout the domain.



* This work adopts the generalised cost of Huang et al. (2009), which adds the walking time per unit distance (the inverse of speed) to a discomfort term as shown below:



* \[ c(\\rho)=\\frac{1}{f(\\rho)}+g(\\rho), \\qquad g(\\rho)=k\\rho^{2}, \\quad k=0.002 \\tag{3} ]



* Here k carries the units needed to express g in s/m. A larger k makes pedestrians accept longer routes to avoid congestion. The potential then satisfies the Eikonal equation. The value of K is taken to be equal to 0.002 (m^3 \* s/ped^2) through out the paper, in accordance to Huang et al (2009).



* \[ \\lVert\\nabla\\phi\\rVert=c(\\rho), \\qquad \\phi=0 \\text{ on } \\Gamma\_e \\tag{4} ]



* so that φ is the minimum cost to the destination under the conditions prevailing at time t. Pedestrians therefore minimise their travel time plus the discomfort experienced along the way. *They respond to current conditions without anticipating future ones, which is the reactive dynamic user equilibrium principle (Huang et al., 2009). (This line needs more reviews)*



**Hypothesis 4: Conservation of pedestrians**



* Unlike the three behavioural hypotheses above, this is a physical conservation law. In the absence of sources or sinks inside the domain, the rate of change of density balances the net flux:



\[ \\frac{\\partial\\rho}{\\partial t}+\\nabla\\cdot\\left(\\rho\\,\\mathbf{v}\\right)=0 \\tag{5} ]



* Equations (1)–(5) form a coupled system: the density determines the cost, the cost determines the potential, and the potential determines the direction in which the density is transported.



**Initial and boundary conditions**



* The system is closed by (Huang et al., 2009)



* \[ \\rho(\\mathbf{x},0)=\\rho\_0(\\mathbf{x}) \\text{ in } \\Omega, \\qquad \\mathbf{F}\\cdot\\mathbf{n}=q\_{in}(\\mathbf{x},t) \\text{ on } \\Gamma\_i, \\qquad \\mathbf{F}\\cdot\\mathbf{n}=0 \\text{ on } \\Gamma\_w \\tag{6} ]



* together with φ = 0 on Γe. Here n is the unit normal (pointing into the domain on Γi) and qin is the inflow demand.





###### **3.3 Multi-type crowd**



* Hughes (2002) extends the model to N pedestrian types. Each type i has its own density ρi and potential φi, and all types interact through the total density



\[ \\rho=\\sum\_{i=1}^{N}\\rho\_i \\tag{7} ]



* The central assumption is that the speed and discomfort of each type depends on the total density ρ rather than on its own density. Each type obeys



* \[ \\frac{\\partial\\rho\_i}{\\partial t}+\\nabla\\cdot\\left(\\rho\_i\\,\\mathbf{v}\_i\\right)=0, \\qquad \\mathbf{v}\_i=-f\_i(\\rho)\\frac{\\nabla\\phi\_i}{\\lVert\\nabla\\phi\_i\\rVert}, \\qquad i=1,\\dots,N \\tag{8} ]



In Hughes’ original formulation, discomfort enters as a dimensionless multiplicative factor gH(ρ) ≥ 1:



\[ \\lVert\\nabla\\phi\_i\\rVert=\\frac{1}{g\_H(\\rho)\\,f\_i(\\rho)} \\tag{9} ]



For types that differ in walking ability, Hughes considers a speed βi f(ρ) for type i, where βi is of order unity. All types then share the same jam density.



In the present notation, the additive cost of Eq. (3) can be carried over to each type as



\[ \\lVert\\nabla\\phi\_i\\rVert=\\frac{1}{f\_i(\\rho)}+g\_i(\\rho), \\qquad \\phi\_i=0 \\text{ on } \\Gamma\_{e,i} \\tag{10} ]



Equation (10) is an extension adopted here; Huang et al. (2009) treat only a single type.





References



Greenshields, B.D., 1934. A study of traffic capacity. Proceedings of the Highway Research Board 14, 448–477.



Huang, L., Wong, S.C., Zhang, M., Shu, C.-W., Lam, W.H.K., 2009. Revisiting Hughes’ dynamic continuum model for pedestrian flow and the development of an efficient solution algorithm. Transportation Research Part B 43 (1), 127–141.



Hughes, R.L., 2002. A continuum theory for the flow of pedestrians. Transportation Research Part B 36 (6), 507–535.

