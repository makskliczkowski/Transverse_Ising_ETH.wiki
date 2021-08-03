Welcome to the Transverse_Ising_ETH wiki!
Here we present a C++ code to work on the transverse-field Ising model with either disorder or symmetry sectors to exclude any degeneracy. The idea is to prove the ETH in Ising-like systems.  

# Using the model

The program is layed out as follows: a general virtual class _IsingModel_ containing the most generic methods has two derived classes, one with disorder, the other with symmetries denoted respectively as _IsingModel_sym_ and _IsingModel_disorder_. In _main.cpp_ tests are performed where you can simply change the name of the class (in the unique pointer) to get the same outcome but for the other model.

Each model has its own hamiltonian creation, as the basis for the model with symmetries is entirely different.

# Exact diagonalization and basis creation

The basis is created in the constructor of the given model. As using disorder prohibits any symmetries, the full Hilbert space is used. Contrarily for the model with symmetries a multi-threaded **generate_mapping()** procedure is used. BY iterating over the original Hilbert space only the representative states for a given symmetry group are kept, for instance:
|0001> and |0010>, |0100>.. are equivalent by translation. Spin flip symmetry additionally include |1110>,etc.. to the same symmetry group - called the super-equivalent class.

The **generate_mapping()** method splits the original Hilbert space onto threads and each thread is assigned with a _map_threaded_ and the method _mapping_kernel(..)_ is called, which are concatenated after all threads finish (soon the parallelization will be switched to the GPU). The functionality of the _mapping_kernel(...)..._ function will be presented in the next section.


After the mapping is generated the neighbors are set for each site in the model (not necessary in 1D, however, useful for generalization to higher dimensions) by _set_neighbors()_. Then, the method _hamiltonian()_ (as the name suggests) builds the hamiltonian matrix for the model. In the case of disorder it is straightforward, while for symmetries it is way more difficult. Within the _hamiltonian()_ a function _setHamiltonianElem(...)_ is called to set the off-diagonal elements, which are harder to find: it finds the representative state of super-equivalent group.




# Including symmetries

The included symmetries are:
* translation symmetry (the k=0 sector is chosen)
* reflection symmetry (even parity block)
* spin-flip symmetry 

The last one is broken at the presence of a uniform perpendicular magnetic field, while all of them are broken by disorder.


The most intriguing question is how to include such non-trivial symmetries. The answer may or may not be as straightforward as you may think:
Firstly, the _mapping_kernel(...)_ contains the decision to include states in the reduced basis. Regarding the translation symmetry the algorithm consists of a simple loop other each translation of a given basis state and choosing the one with the lowest index in the original Hilbert space. In order to join the other symmetries one starts from a basis state |s> and acts on it with the reflection (R) and spin-flip (X) symmetry producing the states: R|s>, X|s> and RX|s>. Then in a similar fashion the algorithm iterates over each translation of the produced states and the |s> state, while keeping the minimal index among the four classes of states.
