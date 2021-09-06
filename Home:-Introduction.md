This is a numerical project aims at simulating the evolution of an ![f1] diocotron mode of a pure electron plasma core, when a thin dilute halo of electron expands across the mode resonant radius. This simulation is inspired by an [experiment](http://nnp.ucsd.edu/pdf_files/AAK_DiocDamp_PhysRevLett_112_115003.pdf) in the UCSD nonneutral plasma group.

The simulation considers a region surrounded by a perfectly conducting wall of radius ![f2]. Inside the wall we have a pure electron plasma core of radius ![f3], magnetized by a magnetic field ![f4]. Electrons carry out [drift motion](https://en.wikipedia.org/wiki/Guiding_center) of ![f5]. In canonical variables, ![f6] is the canonically conjugate pair, with the potential energy ![f7] being the Hamiltonian. In this formulation of variables, the ![f8]-drift motion is fully consistent with the [Hamilton's equations of motion](https://en.wikipedia.org/wiki/Hamiltonian_mechanics). Particularly for the cylindrical core, the entire core drift-rotates in the counter-clockwise direction with a frequency ![f9]. Considering the plasma flow as a whole, the [continuity equation](https://en.wikipedia.org/wiki/Continuity_equation) is ![f10], with the second term being the [Poisson bracket](https://en.wikipedia.org/wiki/Poisson_bracket). Meanwhile the [Poisson's equation](http://scienceworld.wolfram.com/physics/PoissonsEquation.html) ![f11] also has to be satisfied.

Consider an ![f12] diocotron mode where the core is elliptically deformed, with a surface ripple displacement ![f13]. This mode is [supported by the drift-Poisson system](http://nnp.ucsd.edu/pdf_files/PF02397.PDF), with the frequency ![f14]. As one scan the radius outward from the core, the angular drift velocity ![f15] decreases. At a certain radius, the angular drift velocity matches with the mode frequency by ![f16], and the flow is in resonance with the mode. That resonant radius is ![f17].

The subject of investigation is the interaction between the mode and a thin halo outside the core. What we have in mind is a thin halo of low-density spreading radially outward due to particle transport. As particles spread outwards and reach the resonance radius, we expect strong interaction with the mode and therefore changing the mode amplitude and frequency.

[[https://raw.githubusercontent.com/chimchiyung/meq2_sim_expanding_halo/plots/mode_illustration.png]] [[https://github.com/chimchiyung/meq2_sim_expanding_halo/blob/plots/density_illustration.png]]

For more details, there is a [write-up in PDF](https://github.com/chimchiyung/meq2_sim_expanding_halo/blob/plots/m%3D2%20damping%20paper.pdf) for the project, published in 2021.

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=m=2
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=R_w
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=R_c
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=\mathbf{B}=B\hat{z}
[f5]: http://chart.apis.google.com/chart?cht=tx&chl=\mathbf{v}=c\mathbf{E}\times\mathbf{B}/B^2
[f6]: http://chart.apis.google.com/chart?cht=tx&chl=(\theta,P_\theta=eBr^2/2c)
[f7]: http://chart.apis.google.com/chart?cht=tx&chl=H=e\phi
[f8]: http://chart.apis.google.com/chart?cht=tx&chl=\mathbf{E}\times\mathbf{B}
[f9]: http://chart.apis.google.com/chart?cht=tx&chl=\omega_E=\omega_p^2/(2\Omega_c)
[f10]: http://chart.apis.google.com/chart?cht=tx&chl=\partial_tn%2B[n,H]=0
[f11]: http://chart.apis.google.com/chart?cht=tx&chl=\nabla^2\phi=-4{\pi}ne
[f12]: http://chart.apis.google.com/chart?cht=tx&chl=m=2
[f13]: http://chart.apis.google.com/chart?cht=tx&chl=D_2
[f14]: http://chart.apis.google.com/chart?cht=tx&chl=\omega_2=\frac{\omega_E}{2}[1%2B\frac{R_c^4}{R_w^4}]
[f15]: http://chart.apis.google.com/chart?cht=tx&chl=\omega_E(r)=\omega_E/r^2
[f16]: http://chart.apis.google.com/chart?cht=tx&chl=\omega_E(r_2)=\omega_2/2
[f17]: http://chart.apis.google.com/chart?cht=tx&chl=r_2=R_c\sqrt{\frac{2}{1%2BR_c^4/R_w^4}}
