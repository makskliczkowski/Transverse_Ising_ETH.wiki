## Model-based parameters
General in `IsingModel` template class (both `IsingModel_disorder` and `IsingModel_sym` inherits from `IsingModel` class):

`int L` system size (number of sites in the chain)

`double J` exchange integral constant on each site (mostly set to value J=1)

`double g` transverse-field strength

`double h` uniform perpendicular magnetic field (the disorder is fluctuating around this value)

`int _BC` boundary conditions for the model (see [Introduction](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Introduction))

`vector<u64> mapping;` mapping from reduced to original basis

`vector<cpx> normalisation connected to the representative states

`vector<int> nearest_neighbors` and 'vector<int> next_nearest_neighbors' vectors of nn and nnn:
for example:
nearest_neighbors is vector of nearest neighbors (at the index j is the neighbor of the j-th site)

`string info` info about the current model

`u64 N` dimension of Hilbert space (`typedef uint64_t u64;`) or a mapping size

`u64 E_av_idx` unsigned long long for average energy index


### Only usable in `IsingModel_disorder` class:

`double w, J0, g0` strengths of the disorder for corresponding fields

`vec dh, vec dJ, vec dg` vectors containing disorder for each corresponding field at each site from uniform real distribution (-df,df)

### Only usable in `IsingModel_sym` class:

`struct symmetries` is a structure containing `k_sym` which is the quasimomentum l*2π/L, `p_sym` = +-1 is a parity sector 
eigenvalue, `x_sym` = +-1 is a spin flip sector eigenvalue

`k_sector` is an information for the later functions to include parity symmetry, which is valid for k_sym = 0 or π

`k_exponents` is a precaluculated exponents vector for performance purpose

## Main fields used in the code
`mat H` Hamiltonian matrix

`vec eigenvalues` vector of eigenenergies of the model

`mat eigenvectors` matrix containing eigenvectors as columns

`std::mutex my_mute_button` mutex defined to control data races in multithreaded environment

## Common abbreviations:

* EC - equivalent class - class of the states that are equivalent in the Hilbert space due to symmetry properties (here the translations)

* SEC - super equivalent class - again, those are the states that are equivalent, but also take into account the R, X and RX symmetries. 

* SRS - super representative state - the representative (with minimal index in the original binary basis) of a given SEC

### [![f104] Introduction](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Introduction)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [![f103] Basis creation](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Model-basics-and-basis-build)
### [HOME](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [![f102] User Interface](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/User-interface)


[f101]: http://chart.apis.google.com/chart?cht=tx&chl=\leftarrow
[f102]: http://chart.apis.google.com/chart?cht=tx&chl=\rightarrow
[f103]: http://chart.apis.google.com/chart?cht=tx&chl=\Longrightarrow
[f104]: http://chart.apis.google.com/chart?cht=tx&chl=\uparrow