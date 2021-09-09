## Model-based parameters
General in `IsingModel` template class (both `IsingModel_disorder` and `IsingModel_sym` inherits from `IsingModel` class):

`int L` system size (number of sites in the chain)

`double J` exchange integral constant on each site (mostly set to value J=1)

`double g` transverse-field strength

`double h` uniform perpendicular magnetic field (the disorder is fluctuating around this value)

'int _BC' boundary conditions for the model (see [Introduction](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Introduction)

`bool use_mapping` boolean value to determine if use the mapping to reduced basis (with disorder it always is set to false)

`std::vector<u64> mapping;` mapping from reduced to original basis

`std::vector<int> periodicity;` periodicity of basis states in equivalent classes


### Only usable in `IsingModel_disorder` class:

`double disorder_strength` strength of the disorder

`vec dh` vector containing disorder at each site: 

`dh(j) = disorder_strength * uniform_distribution<real>(-1,1)`


## Main fields used in the code
`mat H` Hamiltonian matrix

`vec eigenvalues` vector of eigenenergies of the model

`mat eigenvectors` matrix containing eigenvectors as columns

`u64 N` dimension of Hilbert space (`typedef uint64_t u64;`)

`std::vector<int> nearest_neighbors` vector of nearest neighbors (at the index j is the neighbor of the j-th site)

`std::mutex my_mute_button` mutex defined to control data races in multithreaded environment

## Common abbreviations:

* EC - equivalent class - class of the states that are equivalent in the Hilbert space due to symmetry properties (here the translations)

* SEC - super equivalent class - again, those are the states that are equivalent, but also take into account the R, X and RX symmetries. 

* SRS - super representative state - the representative (with minimal index in the original binary basis) of a given SEC

### [![f104] Introduction](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Introduction)
### [HOME](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [![f102] Basis creation](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Model-basics-and-basis-build)

[f101]: http://chart.apis.google.com/chart?cht=tx&chl=\leftarrow
[f102]: http://chart.apis.google.com/chart?cht=tx&chl=\rightarrow
[f103]: http://chart.apis.google.com/chart?cht=tx&chl=\Longrightarrow
[f104]: http://chart.apis.google.com/chart?cht=tx&chl=\uparrow