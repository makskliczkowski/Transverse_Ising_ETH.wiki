HERE DESCRIBE PARSER AND LIST THE MOST GENERAL CLASS FIELDS ETC.

the shit below may be deleted

# Using the model

The program is layed out as follows: a general virtual class _IsingModel_ containing the most generic methods has two derived classes, one with disorder, the other with symmetries denoted respectively as _IsingModel_sym_ and _IsingModel_disorder_. In _main.cpp_ tests are performed where you can simply change the name of the class (in the unique pointer) to get the same outcome but for the other model.

Each model has its own hamiltonian creation, as the basis for the model with symmetries is entirely different.

# Exact diagonalization and basis creation

The basis is created in the constructor of the given model. As using disorder prohibits any symmetries, the full Hilbert space is used. Contrarily for the model with symmetries a multi-threaded **generate_mapping()** procedure is used. BY iterating over the original Hilbert space only the representative states for a given symmetry group are kept, for instance:
|0001> and |0010>, |0100>.. are equivalent by translation. Spin flip symmetry additionally include |1110>,etc.. to the same symmetry group - called the super-equivalent class.

The **generate_mapping()** method splits the original Hilbert space onto threads and each thread is assigned with a _map_threaded_ and the method _mapping_kernel(..)_ is called, which are concatenated after all threads finish (soon the parallelization will be switched to the GPU). The functionality of the _mapping_kernel(...)..._ function will be presented in the next section.


After the mapping is generated the neighbors are set for each site in the model (not necessary in 1D, however, useful for generalization to higher dimensions) by _set_neighbors()_. Then, the method _hamiltonian()_ (as the name suggests) builds the hamiltonian matrix for the model. In the case of disorder it is straightforward, while for symmetries it is way more difficult. Within the _hamiltonian()_ a function _setHamiltonianElem(...)_ is called to set the off-diagonal elements, which are harder to find: it finds the representative state of super-equivalent group.



### [HOME](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [![f102] Basis creation](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Model-basics-and-basis-build)
### [![f103] List of model variables](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Main-elements-of-the-code)

[f101]: http://chart.apis.google.com/chart?cht=tx&chl=\leftarrow
[f102]: http://chart.apis.google.com/chart?cht=tx&chl=\rightarrow
[f103]: http://chart.apis.google.com/chart?cht=tx&chl=\Longrightarrow
[f104]: http://chart.apis.google.com/chart?cht=tx&chl=\uparrow