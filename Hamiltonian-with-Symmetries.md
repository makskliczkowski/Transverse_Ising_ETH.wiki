On the one hand creating the mapping is not problematic, however operating within the reduced Hilbert space may be quite tricky as we need to define momentum states (or semi-momentum states with parity symmetry and different k sector). For the purpose of this Wiki we merely describe the algorithm to produce the Hamiltonian matrix elements.

To get the matrix elements of hamiltonian we need to "act" with the matrix H on each of the basis states in the reduced basis. Therefore we simply iterate over the reduced Hilbert space: k from 0 to N (reduced Hilbert space size); (there is no longer the need to construct basis states as limiting ourselfs to decimal representation is sufficient). For the diagonal terms (the terms with ![f1]) it is pretty straightforward as the basis states are not changed. Then we simply add (remember the sum over sites, which is a simple loop over the base vectors)

![f2]

and 

![f3] 

to the diagonal of the Hamiltonian `H(k,k)`; or in the form of the code:

`H(k, k) += J * s_i * s_j + h * s_i;`

with

`s_i = (checkBit(k, j) ? 1.0 : -1.0;`

`s_j = (checkBit(k, nearest_neighbors[j]]) == 1) ? 1.0 : -1.0;`

with `checkBit(...)` returning the bit at specified position (the 64-bit 1 is shifted by j position using right-shift and then it the AND gate is applied with the input number).
The off-diagonals are tricky as the momentum states are quite non-trivial to build. By acting with ![f4] the spin is flipped on site ![f5] (the bit is negated) and a new state is formed, whose index we need to find. Those kind of local operators are the ones that can potentially break the symmetry sector we are in. Thus, we call the method

`setHamiltonianElem(u64 k, double value, u64 base_idx)`

where `base_idx` is the new basis index obtained by flipping one bit at a specific site using `flip(...)` and `value` is the value of the matrix element (here it is g in the hamiltonian). The algorithm searches the SRS related to this new state similarly as it was done in the `mapping_kernel(..)` method, returning the index `min` of the SRS and symmetry eigenvalue in `find_rep_and_sym_eigval()` (which is a more general function and providing the eigenvalue of returning to the representative from a given state. Rememeber! This index is in the original basis and we need to find the index in the reduced basis (the index of the element `min` in the `mapping` vector using binary_search). 

Before setting the matrix element, we firstly need to change the `value` by the normalization conditions of the momentum states, which are stored in the `normalization` vector (passed to the aforementioned function), thus:

`H(idx, k) += value * sym_eig;`

with

`cpx val = translation_eig * (sector_alfa.normalisation[idx] / normalisation_beta) * double(sgn(sym_eig));`

It is then crucial to understand why in translation_eig the `abs(sym_eig) - 1` is taken in `find_rep_and_sym_eigval(...)`. In order to keep all the possible symmetry generators eigenvalues, we always return the number of rotations + 1 and multiply it by the values (+-1)(+-1) for p and x, which are corresponding to the closest generation path to the already mentioned representative.  

Voila! Now the model is ready to be diagonalized!


### [![f104] Model with Symmetries](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Symmetries)
### [Hilbert space with Symmetries ![f101]](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Hilbert-space-with-Symmetries) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [HOME](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [![f102] Matrix Elements](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Operators-and-matrix-elements)

[f101]: http://chart.apis.google.com/chart?cht=tx&chl=\leftarrow
[f102]: http://chart.apis.google.com/chart?cht=tx&chl=\rightarrow
[f103]: http://chart.apis.google.com/chart?cht=tx&chl=\Longrightarrow
[f104]: http://chart.apis.google.com/chart?cht=tx&chl=\uparrow



[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\sigma^z_\ell
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=h{b_\ell}
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=J_\ell{b_\ell}b_{\ell%2b1}
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=\sigma^x_\ell
[f5]: http://chart.apis.google.com/chart?cht=tx&chl=\ell