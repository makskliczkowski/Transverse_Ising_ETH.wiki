On the one hand creating the mapping is not problematic, however operating within the reduced Hilbert space may be quite tricky as we need to define momentum states (or semi-momentum states with parity symmetry and different k sector). For the purpose of this Wiki we merely describe the algorithm to produce the Hamiltonian matrix elements.

To get the matrix elements of hamiltonian we need to "act" with the matrix H on each of the basis states in the reduced basis. Therefore we simply iterate over the reduced Hilbert space: k from 0 to N (reduced Hilbert space size); in each iteration we construct the `base_vector` as the k-th element of the reduced basis in binary form. For the diagonal terms (the terms with ![f1]) it is pretty straightforward as the basis states are not changed. Then we simply add (remember the sum over sites, which is a simple loop over the base vectors)

![f2]

and 

![f3] 

to the diagonal of the Hamiltonian `H(k,k)`; or in the form of the code:

`H(k, k) += J[j] * (base_vector[j] - 0.5) * (base_vector[nearestneighbor[j]] - 0.5) + h * (base_vector[j] - 0.5);`


The off-diagonals are tricky as the momentum states are quite non-trivial to build. By acting with ![f4] the spin is flipped on site ![f5] (the bit is negated) and a new state is formed, whose index we need to find. Thus, we call the method

`setHamiltonianElem(u64& k, double value, std::vector<bool>&& temp)`

where `temp` is the new state and `value` is the value of the matrix element (here it is g in the hamiltonian). The algorithm is this methods searches the SRS related to this new state similarly as it was done in the `mapping_kernel(..)` method; returning the index `min` of the SRS. Rememeber! This index is in the original basis and we need to find the index in the reduced basis (the index of the element `min` in the `mapping` vector using binary_search). 

Before setting the matrix element, we firstly need to change the `value` by the normalization conditions of the momentum states, which are stored in the `periodicity` vector, thus:

`value = value * sqrt((double)periodicity[k] / (double)periodicity[idx]);`

Lastly, the matrix element is set as:

`H(idx, k) += value;`

 Now the model is ready to be diagonalized!


### [![f104] Model with Symmetries](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Symmetries)
### [Hilbert space with Symmetries ![f101]](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Hilbert-space-with-Symmetries) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [HOME](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [![f102] Model with disorder](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Disordered-perpendicular-field)

[f101]: http://chart.apis.google.com/chart?cht=tx&chl=\leftarrow
[f102]: http://chart.apis.google.com/chart?cht=tx&chl=\rightarrow
[f103]: http://chart.apis.google.com/chart?cht=tx&chl=\Longrightarrow
[f104]: http://chart.apis.google.com/chart?cht=tx&chl=\uparrow



[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\sigma^z_\ell
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=h\left(b_\ell-\frac{1}{2}\right)
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=J_\ell\left(b_\ell-\frac{1}{2}\right)\left(b_{\ell%2b1}-\frac{1}{2}\right)
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=\sigma^x_\ell
[f5]: http://chart.apis.google.com/chart?cht=tx&chl=\ell