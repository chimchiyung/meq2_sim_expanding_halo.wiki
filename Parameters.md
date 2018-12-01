The sizes of different physical quantities are chosen with the published [experiment](http://nnp.ucsd.edu/pdf_files/AAK_DiocDamp_PhysRevLett_112_115003.pdf) as reference. Some quantities are deduced using the formulae in the [Plasma Formulary](https://www.nrl.navy.mil/ppd/sites/www.nrl.navy.mil.ppd/files/pdfs/NRL_FORMULARY_18.pdf).

The grounded container has a wall radius ![f1], and the plasma core radius is ![f2]. We choose the halo expansion velocity by mobility to be ![f3]. The core density is ![f4], and the halo density is ![f5]. The magnetic field strength is ![f6].

The ![f7]-drift frequency of the plasma core is given by ![f8], where ![f9] is the plasma frequency and ![f10], calculated referring to the Plasma Formulary. This drift frequency is important because ![f11] sets the unit of time in the simulation. The unit of length is the core radius ![f12].

The parameters are set via the script [parmtrconv.f90](https://github.com/chimchiyung/meq2_sim_expanding_halo/blob/master/parmtrconv.f90).

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=R_w=3.5\text{cm}
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=R_c=1.9\text{cm}/\sqrt{2}=1.35\text{cm}
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=v_r=0.08\text{cm}/\text{s}
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=n_c=10^7\text{cm}^{-3}
[f5]: http://chart.apis.google.com/chart?cht=tx&chl=n_h=10^5\text{cm}^{-3}
[f6]: http://chart.apis.google.com/chart?cht=tx&chl=B=1.2\times10^4\text{G}
[f7]: http://chart.apis.google.com/chart?cht=tx&chl=\mathbf{E}\times\mathbf{B}
[f8]: http://chart.apis.google.com/chart?cht=tx&chl=\omega_E=\omega_p^2/(2\Omega_c)
[f9]: http://chart.apis.google.com/chart?cht=tx&chl=\omega_p
[f10]: http://chart.apis.google.com/chart?cht=tx&chl=\Omega_c
[f11]: http://chart.apis.google.com/chart?cht=tx&chl=1/\omega_E
[f12]: http://chart.apis.google.com/chart?cht=tx&chl=R_c