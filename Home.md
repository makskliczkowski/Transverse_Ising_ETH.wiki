Welcome to the Transverse_Ising_ETH wiki!

# Exact diagonalization and basis creation

The basis is created in the constructor of the given model. As using disorder prohibits any symmetries, the full Hilbert space is used. Contrarily for the model with symmetries a multithreaded **generate_mapping()** procedure is used. BY iterating over the oiriginal Hilbert space only the representative states for a given symmetry group are kept, for instance:
|0001> and |0010>, |0100>.. are equivalent by translation. Spin flip symmetry additionally include |1110> to the same symmetry group - called the super-equivalent class.

The **generate_mapping()** method splits the original Hilbert space onto threads and each thread is assigned with a _map_threaded_, which are concatenated after all threads finish (soon the parallelization will be switched to the GPU).




# Including symmetries

The included symmetries are:
* translation symmetry (the k=0 sector is chosen)
* reflection symmetry (even parity block)
* spin-flip symmetry 

The later two are broken at the presence of a uniform perpendicular magnetic field, while the former is broken by disorder.
