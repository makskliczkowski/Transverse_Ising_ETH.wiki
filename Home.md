Welcome to the Transverse_Ising_ETH wiki!

# Exact diagonalization and basis creation

The basis is created in the constructor of the given model. As using disorder prohibits any symmetries, the full Hilbert space is used. Contrarily for the model with symmetries a multithreaded generate_mapping() procedure is used. BY iterating over the oiriginal Hilbert space only the representative states for a given symmetry group are kept, for instance:


# Including symmetries

The included symmetries are:
* translation symmetry (the k=0 sector is chosen)
* reflection symmetry (even parity block)
* spin-flip symmetry 

The later two are broken at the presence of a uniform perpendicular magnetic field, while the former is broken by disorder.
