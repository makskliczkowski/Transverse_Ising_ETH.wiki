## The idea of introducing disorder
In order to be sure to check whether the system has the ETH properties it is crucial to get rid of the eigen degenerations. One way to do this is to include all of the possible symmetries and calculate the quantities only in one of the symmetry sectors as described before. Alternatively, one could potentially introduce a real-space lattice site dependent disorder, which in this model is done via setting up the initial perpendicular magnetic field _h_ and via the disorder_strength parameter control the randomness given at each site from the uniform distribution (for each random variable in the model),

_dh = U(0,1)*disorder_strength_.

The disorder should ultimately be small enough not to perturbate the system strongly and cause the system to localize (many-body localization). The Hamiltonian of the system with disorder is then:

![f1]


One can easily check, that such a Hamiltonian does not conserve any symmetry, especially point symmetries. Such computations require tremendous amounts of RAM usage, but up to L=18 sites can be studied on clusters. The random deviations are taken from the uniform distribution as:

![f2]

![f3]

![f4]


### [Model with symmetries ![f101] ](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Symmetries) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [HOME](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [ ![f102] Results](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Results)
### [![f103] Introduction](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Disorder-Introduction)
### [![f103] Hamiltonian with disorder](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Hamiltonian-with-disorder)

[f101]: http://chart.apis.google.com/chart?cht=tx&chl=\leftarrow
[f102]: http://chart.apis.google.com/chart?cht=tx&chl=\rightarrow
[f103]: http://chart.apis.google.com/chart?cht=tx&chl=\Longrightarrow
[f104]: http://chart.apis.google.com/chart?cht=tx&chl=\uparrow


[f1]: http://chart.apis.google.com/chart?cht=tx&chl=H=\sum_{\ell=0}^{L-1}\left(\left(J%2B{\delta}J_\ell\right)\sigma^z_\ell\sigma^z_{\ell%2B1}%2B\left(g%2B{\delta}g_\ell\right)\sigma^x_\ell%2B(h%2B{\delta}h_\ell)\sigma^z_\ell\right)
[f2]: http://chart.apis.google.com/chart?cht=tx&chl={\delta}J_\ell\in\left(-J_0,J_0\right)
[f3]: http://chart.apis.google.com/chart?cht=tx&chl={\delta}g_\ell\in\left(-g_0,g_0\right)
[f4]: http://chart.apis.google.com/chart?cht=tx&chl={\delta}h_\ell\in\left(-w,w\right)
