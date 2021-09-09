Let us review the basic of the class `IsingModel_sym`:

In the `main.cpp` file an instance is created using uniqe pointers:

`std::unique_ptr<IsingModel> Model(new IsingModel_sym(L, J, g, h));`

In the constructor the values of the variables are assigned, then we call:

`generate_mapping()`

to create the mapping to the reduced basis (described here: [Build the reduced Hilbert space](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Hilbert-space-with-Symmetries)). The dimension of the Hilbert space `N` is then the size of the `mapping` vector.
In the same step we call the:

`get_symmetry_normalization(base_vector, j)` to save the normalisation for each state, as it is the crutial part of finding any operator matrix elements. 

After that we set the neighbors for each site

`set_neighbors()`

where we simply check the boundary conditions, for instance for PBC we write `nearest_neighbor[j=0,..,L-2]=j+1` and `nearest_neighbor[L-1]=0`. For OBC we omit set the neighbor for the last site as -1 to omit correlations between the last and first site.

Lastly we generate the hamiltonian matrix

`hamiltionian()`

described here: [The Hamiltonian](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Hamiltonian-with-Symmetries)

### [![f104] Model with symmetries](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Symmetries)
### [HOME](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [![f102] Hilbert space with Symmetries](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Hilbert-space-with-Symmetries)

[f101]: http://chart.apis.google.com/chart?cht=tx&chl=\leftarrow
[f102]: http://chart.apis.google.com/chart?cht=tx&chl=\rightarrow
[f103]: http://chart.apis.google.com/chart?cht=tx&chl=\Longrightarrow
[f104]: http://chart.apis.google.com/chart?cht=tx&chl=\uparrow