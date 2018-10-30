This is a numerical project aims at simulating the evolution of an ![f1] diocotron mode of a pure electron plasma core, when a thin dilute halo of electron expands across the mode resonant radius. This simulation is inspired by an [experiment](http://nnp.ucsd.edu/pdf_files/AAK_DiocDamp_PhysRevLett_112_115003.pdf) in the UCSD nonneutral plasma group.

The simulation considers a region surrounded by a perfectly conducting wall of radius ![f2]. Inside the wall we have a pure electron plasma core of radius ![f3], magnetized by a magnetic field ![f4]. Electrons carry out [drift motion](https://en.wikipedia.org/wiki/Guiding_center) of ![f5]. In canonical variables, ![f6] is the canonically conjugate pair, with the potential energy ![f7] being the Hamiltonian. In this formulation of variables, the ![f8]-drift motion is fully consistent with the [Hamilton's equations of motion](https://en.wikipedia.org/wiki/Hamiltonian_mechanics). Considering the plasma flow as a whole, the [continuity equation](https://en.wikipedia.org/wiki/Continuity_equation) is ![f9], with the second term being the [Poisson bracket](https://en.wikipedia.org/wiki/Poisson_bracket). Self-consistently the [Poisson's equation](http://scienceworld.wolfram.com/physics/PoissonsEquation.html) ![f10] also has to be satisfied.



[f1]: http://chart.apis.google.com/chart?cht=tx&chl=m=2
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=R_w
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=R_c
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=\mathbf{B}=B\hat{z}
[f5]: http://chart.apis.google.com/chart?cht=tx&chl=\mathbf{v}=c\mathbf{E}\times\mathbf{B}/B^2
[f6]: http://chart.apis.google.com/chart?cht=tx&chl=(\theta,P_\theta=eBr^2/2c)
[f7]: http://chart.apis.google.com/chart?cht=tx&chl=H=e\phi
[f8]: http://chart.apis.google.com/chart?cht=tx&chl=\mathbf{E}\times\mathbf{B}
[f9]: http://chart.apis.google.com/chart?cht=tx&chl=\partial_tn%2B[n,H]=0
[f10]: http://chart.apis.google.com/chart?cht=tx&chl=\nabla^2\phi=-4{\pi}ne