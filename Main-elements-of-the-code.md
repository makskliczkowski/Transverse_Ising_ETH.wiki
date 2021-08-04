# Class `IsingModel` - pure virtual general class
## Model-based parameters
`int L` system size (number of sites in the chain)

`vector<double> J` vector of exchange integral on each site (mostly set to constant value J=1)

`double g` transverse-field strength

`double h` uniform perpendicular magnetic field (the disorder is fluctuating around this value)

## Main fields used in the code
`mat H` Hamiltonian matrix

`vec eigenvalues` vector of eigenenergies of the model

`mat eigenvectors` matrix containing eigenvectors as columns

`u64 N` dimension of Hilbert space (`typedef uint64_t u64;`)

`std::vector<int> nearest_neighbors` vector of nearest neighbors (at the index j is the neighbor of the j-th site)

`std::mutex my_mute_button` mutex defined to control data races in multithreaded environment

## Additional methods
`u64 get_hilbert_size();`,
`mat get_hamiltonian();`,
`vec get_eigenvalues();`,
`mat get_eigenvectors();` - getters of private fields in the class

`virtual void hamiltonian() = 0;`,
`virtual void setHamiltonianElem(...) = 0;` - pure virtual methods overwritten in both model with symmetries and disorder

`void set_neighbours();` fills the `std::vector<int> nearest_neighbors`

`void diagonalization();` diagonalizes the Hamiltonian (fills the `eigenvalues` and `eigenvectors` fields) 
