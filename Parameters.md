The sizes of different physical quantities are chosen with the published [experiment](http://nnp.ucsd.edu/pdf_files/AAK_DiocDamp_PhysRevLett_112_115003.pdf) as reference. Some quantities are deduced using the formulae in the [Plasma Formulary](https://www.nrl.navy.mil/ppd/sites/www.nrl.navy.mil.ppd/files/pdfs/NRL_FORMULARY_18.pdf).

The grounded container has a wall radius ![f1], and the plasma core radius is ![f2]. We choose the halo expansion velocity by mobility to be ![f3] at ![f4]. The core density is ![f5], and the halo density is ![f6]. The magnetic field strength is ![f7].

The ![f8]-drift frequency of the plasma core is given by ![f9], where ![f10] is the plasma frequency and ![f11], calculated referring to the Plasma Formulary. This drift frequency is important because ![f12] sets the unit of time in the simulation. The unit of length is the core radius ![f13].

The mobility expansion velocity of the halo in the ![f14]-space is ![f15] at ![f16]. In our chosen unit of time, ![f17].

In the simulation, the halo consists of discrete line charges of line density ![f18]. The rate that the core emits such line charges is ![f19] in the chosen unit of time and is set in the variable G in the setting script.

The parameters are set via the script [parmtrconv.f90](https://github.com/chimchiyung/meq2_sim_expanding_halo/blob/master/parmtrconv.f90).

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=R_w=3.5\text{cm}
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=R_c=1.9\text{cm}/\sqrt{2}=1.35\text{cm}
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=v_r=0.08\text{cm}/\text{s}
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=r=1.9\text{cm}
[f5]: http://chart.apis.google.com/chart?cht=tx&chl=n_c=10^7\text{cm}^{-3}
[f6]: http://chart.apis.google.com/chart?cht=tx&chl=n_h=10^5\text{cm}^{-3}
[f7]: http://chart.apis.google.com/chart?cht=tx&chl=B=1.2\times10^4\text{G}
[f8]: http://chart.apis.google.com/chart?cht=tx&chl=\mathbf{E}\times\mathbf{B}
[f9]: http://chart.apis.google.com/chart?cht=tx&chl=\omega_E=\omega_p^2/(2\Omega_c)
[f10]: http://chart.apis.google.com/chart?cht=tx&chl=\omega_p
[f11]: http://chart.apis.google.com/chart?cht=tx&chl=\Omega_c
[f12]: http://chart.apis.google.com/chart?cht=tx&chl=1/\omega_E
[f13]: http://chart.apis.google.com/chart?cht=tx&chl=R_c
[f14]: http://chart.apis.google.com/chart?cht=tx&chl=P_\theta
[f15]: http://chart.apis.google.com/chart?cht=tx&chl=\dot{P}_\theta|_T=\frac{eB}{2c}\cdot2rv_r
[f16]: http://chart.apis.google.com/chart?cht=tx&chl=r=1.9\text{cm}
[f17]: http://chart.apis.google.com/chart?cht=tx&chl=\dot{P}_\theta|_T/[P_\theta(R_c)\omega_E]=\frac{2rv_r}{R_c^2}\cdot\frac{1}{\omega_E}
[f18]: http://chart.apis.google.com/chart?cht=tx&chl=\lambda
[f19]: http://chart.apis.google.com/chart?cht=tx&chl=\dot{N}_\lambda