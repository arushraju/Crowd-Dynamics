# 4\. Governing equations

* The governing equations used in this work are those of the continuum model of Hughes (2002), in the form reformulated by Huang et al. (2009), for a two-dimensional walking domain Ω.
* A crowd type is defined by its destination and behavioural characteristics (Hughes, 2002). In a single-type crowd, all pedestrians share both. In a multi-type crowd, groups differ in destination, walking characteristics or both. The governing equations are accordingly stated in two parts: first for the single-type crowd and then for the multi-type crowd.



## 4.1 Definitions and notation

Table 4.1 lists the notation used in this section.

|Symbol|Meaning|Unit|
|-|-|-|
|x = (x, y), t|Position and time|m, s|
|Ω|Walking domain|–|
|Γi|Inflow boundary|–|
|Γe|Exit (destination) boundary|–|
|Γw|Wall (solid) boundary|–|
|qin|Inflow demand across Γi|ped/(m·s)|
|ρ(x, t)|Crowd density|ped/m²|
|ρmax|Jam density, at which walking speed vanishes|ped/m²|
|vmax|Free-flow speed, as density tends to zero|m/s|
|f(ρ)|Walking speed|m/s|
|v = (vx, vy)|Velocity vector|m/s|
|F = ρv|Flux vector|ped/(m·s)|
|φ(x, t)|Potential: minimum instantaneous cost to the destination|s|
|e|Unit vector in the direction of motion|–|
|g(ρ)|Discomfort cost per unit distance|s/m|
|c(ρ)|Total walking cost per unit distance|s/m|
|k|Discomfort constant|m³·s/ped²|
|N|Number of crowd types|–|
|ρi, vi, Fi = ρi vi|Density, velocity and flux of crowd i|as above|
|fi, gi, ci|Walking speed, discomfort and cost of crowd i|as above|
|φi|Potential of crowd i|s|
|Γe,i, qin,i|Exit and inflow demand of crowd i|–, ped/(m·s)|

*Table 4.1: Notation.*



## 4.2 Single-type crowd

The model is based on three behavioural hypotheses and one conservation law. The grouping below is adopted for this work.



### Hypothesis 1.A: Speed–density relation

* The walking speed is determined solely by the surrounding density and the behavioural characteristics of the pedestrians (Hughes, 2002). Hughes notes that no universally accepted form of this relation exists, since the psychological state of pedestrians and the condition of the ground both matter. Here the linear relation of Greenshields (1934), originally proposed for vehicular traffic, is adopted:

$$
f(\\rho)=v\_{max}\\left(1-\\frac{\\rho}{\\rho\_{max}}\\right),\\qquad 0\\le\\rho\\le\\rho\_{max} \\tag{4.1}
$$

* Following Huang et al. (2009), vmax = 2 m/s and ρmax = 10 ped/m² are used throughout this work.



### Hypothesis 2.A: Direction of motion

* Pedestrians of one type share a common assessment of the cost still to be incurred to reach their destination, expressed by a potential φ (Hughes, 2002). Each pedestrian moves so as to reduce this potential as quickly as possible, that is, perpendicular to the contours of constant φ and towards lower values:



$$
\\mathbf{v}=(v\_x,v\_y)=f(\\rho),\\mathbf{e},\\qquad \\mathbf{e}=-\\frac{\\nabla\\phi}{\\lVert\\nabla\\phi\\rVert} \\tag{4.2}
$$



* The walking speed is isotropic: f(ρ) does not depend on the heading, and the potential alone sets the direction (Huang et al., 2009). The whole facility is assumed to be visible to the taller pedestrians, and shorter pedestrians take their direction from them (Hughes, 2002).



### Hypothesis 3.A: Potential, speed and discomfort

* The potential depends on the location of the destination and on the current density distribution. The destination supplies the boundary condition on φ. The density determines the walking speed and the discomfort, which together set the local cost and hence the magnitude of ∇φ throughout the domain.
* This work adopts the generalised cost of Huang et al. (2009), which adds the walking time per unit distance (the inverse of speed) to a discomfort term:



$$
c(\\rho)=\\frac{1}{f(\\rho)}+g(\\rho),\\qquad g(\\rho)=k\\rho^{2},\\quad k=0.002 \\tag{4.3}
$$



* The constant k is expressed in m³·s/ped², so that g is a cost in s/m, and is taken as 0.002 throughout this work, following Huang et al. (2009). A larger k makes pedestrians accept longer routes to avoid congestion. The potential then satisfies the Eikonal equation



$$
\\lVert\\nabla\\phi\\rVert=c(\\rho),\\qquad \\phi=0 \\text{ on } \\Gamma\_e \\tag{4.4}
$$



* so that φ is the minimum cost to the destination under the conditions prevailing at time t. Pedestrians therefore minimise their travel time plus the discomfort experienced along the way. Because φ is computed from the density at the current time, each pedestrian takes the cheapest route under present conditions and does not anticipate how conditions will change. 
* Huang et al. (2009) show that this route choice satisfies the reactive dynamic user equilibrium principle: every used route has the same cost, and no unused route is cheaper.



### Hypothesis 4.A: Conservation of pedestrians

* Unlike the three behavioural hypotheses above, this is a physical conservation law. In the absence of sources or sinks inside the domain, the rate of change of density balances the net flux.\\:



$$
\\frac{\\partial\\rho}{\\partial t}+\\nabla\\cdot\\left(\\rho,\\mathbf{v}\\right)=0 \\tag{4.5}
$$



* This equation is extensively used in Fluid Dynamics to conserve the mass of fluid as it advects. Similar analogy is used here.



* Equations (4.1)–(4.5) form a coupled system: the density determines the cost, the cost determines the potential, and the potential determines the direction in which the density is transported. This transport in turn determines the density at the next time level, which sets the cost at the next step.



### Initial and boundary conditions

* The system is closed by (Huang et al., 2009)



$$
\\rho(\\mathbf{x},0)=\\rho\_0(\\mathbf{x}) \\text{ in } \\Omega,\\qquad \\mathbf{F}\\cdot\\mathbf{n}=q\_{in}(\\mathbf{x},t) \\text{ on } \\Gamma\_i,\\qquad \\mathbf{F}\\cdot\\mathbf{n}=0 \\text{ on } \\Gamma\_w \\tag{4.6}
$$



* together with φ = 0 on Γe. Here n is the unit normal, pointing into the domain on Γi, and qin is the inflow flux of pedestrians.



## 4.3 Multi-type crowd

* Hughes (2002) extends the model to N pedestrian types. Each type i has its own density ρi and potential φi, and all types interact only through the total density



$$
\\rho=\\sum\_{i=1}^{N}\\rho\_i \\tag{4.7}
$$



* The central assumption is that the speed and discomfort of each type depend on the total density ρ rather than on the density of that type alone. The four hypotheses remain the same, with the modifications below.

### Hypothesis 1.B: Speed–density relation

* The walking speed fi(ρ) of crowd i is determined solely by its own behavioural characteristics and the total density around it, whatever the types of the surrounding pedestrians. As in the single-type case, the Greenshields relation is used:



$$
f\_i(\\rho)=v\_{max,i}\\left(1-\\frac{\\rho}{\\rho\_{max}}\\right) \\tag{4.8}
$$



* In this work vmax,i = 2 m/s and ρmax = 10 ped/m² for every crowd.



### Hypothesis 2.B: Direction of motion

Each crowd has its own potential field and moves perpendicular to the contours of constant potential, towards lower values. Each crowd may have a different exit, and its potential field depends on that exit:



$$
\\mathbf{v}\_i=-f\_i(\\rho),\\frac{\\nabla\\phi\_i}{\\lVert\\nabla\\phi\_i\\rVert} \\tag{4.9}
$$

In this paper for multi-crowd problem, every kind crowd has a different exit.



### Hypothesis 3.B: Potential, speed and discomfort

* The potential of crowd i depends on the speed and discomfort of crowd i, both evaluated at the total density:



$$
c\_i(\\rho)=\\frac{1}{f\_i(\\rho)}+g\_i(\\rho),\\qquad g\_i(\\rho)=k\\rho^{2},\\quad k=0.002 \\tag{4.10}
$$



$$
\\lVert\\nabla\\phi\_i\\rVert=c\_i(\\rho),\\qquad \\phi\_i=0 \\text{ on } \\Gamma\_{e,i} \\tag{4.11}
$$



* In this work, the same discomfort constant k = 0.002 m³·s/ped² is used for all crowds.



### Hypothesis 4.B: Conservation of pedestrians

* In the absence of sources or sinks inside the domain, the rate of change of density balances the net flux, for each crowd separately:



$$
\\frac{\\partial\\rho\_i}{\\partial t}+\\nabla\\cdot\\left(\\rho\_i,\\mathbf{v}\_i\\right)=0,\\qquad i=1,\\dots,N \\tag{4.12}
$$



### Initial and boundary conditions

* Each crowd has its own initial density, inflow and exit:



$$
\\rho\_i(\\mathbf{x},0)=\\rho\_{i,0}(\\mathbf{x}) \\text{ in } \\Omega,\\qquad \\mathbf{F}*i\\cdot\\mathbf{n}=q*{in,i}(\\mathbf{x},t) \\text{ on } \\Gamma\_i,\\qquad \\mathbf{F}\_i\\cdot\\mathbf{n}=0 \\text{ on } \\Gamma\_w \\tag{4.13}
$$



* together with φi = 0 on Γe,i. The total density ρ must not exceed ρmax.



## References

Greenshields, B.D., 1934. A study of traffic capacity. Proceedings of the Highway Research Board 14, 448–477.

Huang, L., Wong, S.C., Zhang, M., Shu, C.-W., Lam, W.H.K., 2009. Revisiting Hughes’ dynamic continuum model for pedestrian flow and the development of an efficient solution algorithm. Transportation Research Part B 43 (1), 127–141.

Hughes, R.L., 2002. A continuum theory for the flow of pedestrians. Transportation Research Part B 36 (6), 507–535.

