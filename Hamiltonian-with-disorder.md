Building the Hamiltonian with disorder is very similar to the case with symmetries presented [here](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Hamiltonian-with-Symmetries), especially for the diagonal elements. The only change for diagonal elements is the substitution of ![f1] (uniform magnetic field is substituted with random disorder, fluctuating around h). The strength of disorder, denoted as `disorder_strength`, is set in the main.cpp file (for now), while before creating the hamiltonian, the method `hamiltonian()` generates a random vector of length `L` and amplitude `disorder_strength` using:

`dh = disorder_strength * create_random_vec(L);`

because the method `create_random_vec(u64 N);` creates a random vector of custom length `N` using the uniform distribution between (-1,1), namely:
`uniform_distribution<double>(-1.0,1.0)`.

Contrarily the off-diagonal elements are very easy to implement. As there are no symmetry sectors, no mapping is needed and the original Hilbert space used. Thus after applying the ![f2] operator on the  k-th `base_vector` (found using `int_to_binary(k, base_vector);`), or in other words flipping the bit at site j:

`!base_vector[j]` <- the bit on site j is flipped

Then the method `setHamiltonianElem(k, value, base_vector)` is called, where the index `idx` of the changed `base_vector` is simply found using `idx=binary_to_int(base_vector)` on the new state and the matrix element is written as (no need for periodicity, finding SRS, etc.):

`H(idx, k) += value;`

Now the model is ready to be diagonalized!


### [![f104] Model with disorder](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Disordered-perpendicular-field)
### [Introduction ![f101]](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Disorder-Introduction) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [HOME](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  [ ![f102] Results](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Results)

[f101]: http://chart.apis.google.com/chart?cht=tx&chl=\leftarrow
[f102]: http://chart.apis.google.com/chart?cht=tx&chl=\rightarrow
[f103]: http://chart.apis.google.com/chart?cht=tx&chl=\Longrightarrow
[f104]: http://chart.apis.google.com/chart?cht=tx&chl=\uparrow



[f1]: http://chart.apis.google.com/chart?cht=tx&chl=h{\rightarrow}h%2B{\delta}h_\ell
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=\sigma^x_j