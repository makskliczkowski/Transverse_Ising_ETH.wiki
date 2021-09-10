The transverse field Ising model Hamiltonian is of the form:

![f1]

Capturing properly its properties in the thermodynamic limit and proving the ETH principle requires advanced computational methods, as large systyem sizes need to be studied. An important point of view is the inclusion of symmetry sector to effectively reduce the size of the hamiltonian matrix. The transverse-field Ising model conserves the symmetries:
* translation symmetry (the k=0 sector is chosen)
* reflection symmetry (even parity block for k=0 or k = π)
* spin-flip symmetry (only for h=0)

The last one is broken at the presence of a uniform perpendicular magnetic field, while all of them are broken by disorder. They are especially important for studying the ETH as we need to eliminate any kind of degeneracy in the system. To achieve this one could introduce disorder in the system, which will be described in the next section.


The most intriguing question is how to include such non-trivial symmetries. The answer may or may not be as straightforward as one may think:

Let's start from a given basis state (from the original basis) ![f2], where ![f3] is the spin on the ith site (either up or down). Then the algorithm checks each translation of this state: 

![f4]

and writes in the reduced basis the representative state (typically the one with the lowest index in the original basis) of this translation generated equivalent class. For the other symmetries a similar operation is performed, but the translations of the states 

![f5]

are considered and the overall lowest index is kept in the reduced basis - the super representative state (SRS). From SRS, most matrix elements need the whole symmetry states to be created from:

![f6]


### [Basis creation ![f101] ](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Model-basics-and-basis-build) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [HOME](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [![f102] Model with disorder](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Disordered-perpendicular-field)
### [![f103] Introduction](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Symmetries-Introduction)
### [![f103] Hilbert space with Symmetries](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Hilbert-space-with-Symmetries)
### [![f103] Hamiltonian with Symmetries](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Hamiltonian-with-Symmetries)
### [![f103] Matrix Elements](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Operators-and-matrix-elements)

[f101]: http://chart.apis.google.com/chart?cht=tx&chl=\leftarrow
[f102]: http://chart.apis.google.com/chart?cht=tx&chl=\rightarrow
[f103]: http://chart.apis.google.com/chart?cht=tx&chl=\Longrightarrow
[f104]: http://chart.apis.google.com/chart?cht=tx&chl=\uparrow


[f1]: http://chart.apis.google.com/chart?cht=tx&chl=H=\sum_{\ell=0}^{L-1}\left(J\sigma^z_\ell\sigma^z_{\ell%2B1}%2Bg\sigma^x_\ell%2Bh\sigma^z_\ell\right)
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=\left|n\right\rangle=\left|b_1,b_2,...,b_L\right\rangle
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=b_i
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=\left|b_2,b_3,...,b_L,b_1\right\rangle,\left|b_3,b_4,...,b_L,b_1,b_2\right\rangle,..
[f5]: http://chart.apis.google.com/chart?cht=tx&chl=R\left|n\right\rangle,X\left|n\right\rangle,RX\left|n\right\rangle
[f6]: http://chart.apis.google.com/chart?cht=tx&chl=|r\rangle=\frac{1}{N\sqrt{|g|}}\sum_{l=0}^{L-1}T^l(1%2bR)(1%2bX)|\tilde{r}\rangle