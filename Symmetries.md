The transverse field Ising model Hamiltonian

![f1]

conserves the symmetries:
* translation symmetry (the k=0 sector is chosen)
* reflection symmetry (even parity block)
* spin-flip symmetry (only for h=0)

The last one is broken at the presence of a uniform perpendicular magnetic field, while all of them are broken by disorder.


The most intriguing question is how to include such non-trivial symmetries. The answer may or may not be as straightforward as you may think:

Let's start from a given basis state (from the original basis) ![f2], where ![f3] is the spin on the ith site (either up or down). Then the algorithm checks each translation of this state: 

![f4]

and writes in the reduced basis the representative state (typically the one with the lowest index in the original basis) of this translation generated equivalent class. For the other symmetries a similar operation is performed, but the translations of the states 

![f5]

are considered and the overall lowest index is kept in the reduced basis (the super representative state).


### [Basis creation ![f101] ](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Model-basics-and-basis-build) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [HOME](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [![f102] Model with Symmetries](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Disordered-perpendicular-field)
### [![f103] : Introduction to symmetries](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Symmetries-Introduction)
### [![f103] : Hilbert space with Symmetries](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Hilbert-space-with-Symmetries)
### [![f103] : Hamiltonian with Symmetries](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Hamiltonian-with-Symmetries)

[f101]: http://chart.apis.google.com/chart?cht=tx&chl=\leftarrow
[f102]: http://chart.apis.google.com/chart?cht=tx&chl=\rightarrow
[f103]: http://chart.apis.google.com/chart?cht=tx&chl=\Longrightarrow
[f104]: http://chart.apis.google.com/chart?cht=tx&chl=\Lleftarrow


[f1]: http://chart.apis.google.com/chart?cht=tx&chl=H=\sum_{\ell=0}^{L-1}\left(J_\ell\sigma^z_\ell\sigma^z_{\ell%2B1}%2Bg\sigma^x_\ell%2Bh\sigma^z_\ell\right)
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=\left|n\right\rangle=\left|b_1,b_2,...,b_L\right\rangle
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=b_i
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=\left|b_2,b_3,...,b_L,b_1\right\rangle,\left|b_3,b_4,...,b_L,b_1,b_2\right\rangle,..
[f5]: http://chart.apis.google.com/chart?cht=tx&chl=R\left|n\right\rangle,X\left|n\right\rangle,RX\left|n\right\rangle