## Mapping to reduced basis

Here we present the algorithm to produce the reduced basis!

The constructor of the Ising model with symmetries calles the method `generate_mapping()`, which organizes the iteration over the whole Hilbert space (basically a loop from ![f1] to ![f2]) onto threads as. It defines

`std::vector<std::vector<u64>> map_threaded(num_of_threads);`

`std::vector<std::thread> threads;`

to separate the mapping (with the normalisation) over threads (to avoid any data race among threads, the mapping is not shared). Then this procedure assigns tasks onto threads:

`threads.emplace_back(&IsingModel_sym::mapping_kernel, this, start, stop, ref(map_threaded[t]), t);`

Here each thread is passed a part of the loop and the method `mapping_kernel(start, stop, map_threaded, thread_id)`; it acts within [start,stop) to find representative states in this section and `push_back()` the elements which are kept in the reduced basis. After each threads finishes the `generate_mapping()` method concatenates all the `map_threaded[t]` from each vector to create the whole mapping from the reduced to the original Hilbert space.


Let's dig into the `mapping_kernel(...)` method:

The algorithm iterates overt the original Hilbert space between [start, stop) and calls on each basis state 

`find_translation_representative(...)`

method, which returns the index `min` of the representative state from a translation group (for instance instead of keeping ![f3] the algorithm chooses the state ![f4] for the reduced basis; i.e. the lowest index from translation). It returns the tuple consisting of the minimal index found and number of translations needed in order to return from the state to the minimal representative. If the current base_vector is the representative state of the translation group and we want to add the remaining symmetries we use the method 

`find_SEC_representative(...)`:

here we act on the given `base_vector` with the R, X and RX symmetry, call again the method
`find_translation_representative(...)`
 but on each of the produced states and return the minimum of the 3 minimal indices `{minR, minX, minRX}` to the `mapping_kernel(...)` method. Lastly, the minimal of both minimas is written in the mapping if the current loop iterator is equal to this index (if this index is lower than the loop iterator then this SRS had to be already written in the basis, as we iterate monotonically over the original basis.

Then if the j'th element is actually the minimum, we look in the function

`get_symmetry_normalization(...)`

in order to find the number of symmetry group generators that transform the given representative onto itself. For each of those, we sum over their generators and return its square root. It may happen for a given symmetry sector that a representative norm is equal to zero, hence it dissapears immediately and the reduced basis is shrunk once more. 

At the and of the `generate_mapping()` method all the `map_threaded[t]` from the threads are merged into one 'mapping', which is then used in the program. Same happens with the normalisation. Additionally some exception are considered to avoid an empty mapping, etc.

## Periodicity of basis states

Before we can start anything with the model we need to find the normalization of the momentum states, which are simply the reproductibility of the SRS. The method `get_symetry_normalization()` fills the `normalization` vector with the appropriate values. The algorithm iterates over the reduced Hilbert space and checks the number of different translation of each `base_vector`, denoted as `period`. 

## Bit manipulation

Contrary to other models, the spin model with bit notation allows for more simplicity in the coding. Especially in the case on operating on the basis states. One no longer needs to use the `int_to_binary(..)` method to create vectors containing a bool representing each site. In the contrary, we can perform all numerical calculations, whilst operating on the decimal representation of a given basis state.

Let's take for instance the rotation of a given basis state (used mainly in the `find_translation_representative(...)` method). Shifting all bits by one place to the left causes the decimal representation to change via the formula:

![f5]

with ![f6] being the first bit, which shifts to the end by a rotation to the left. This manipulation is performed by the `rotate_left(..)` method (there is no right rotation yet, however, the implementation is analogical to the former one). A much more simple example is flipping all the bits in the system (that is applying the spin flip symmetry operator X): then the decimal representation changes as follows (applied using the `flip(..)` method; as a side note this method is also overloaded to flip a specific bit at position k, which is also straightforward but we'll leave the formula as an exercise for the reader):

![f7]

The most problematic operation is the parity operation, which reverses the bit string. The method `reverseBits(...)` uses hexadecimal syntax to reverse a subset of 8 bits and put them at the end of the chain - in other words the chain is splitted into subgroups of 8 and the order of subgroups is changed, while the order within a subgroup is changed using the leftshift bit operator).

### [![f104] Model with Symmetries](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Symmetries)
### [Introduction to symmetries ![f101] ](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Symmetries-Introduction) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [HOME](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [![f102] Hamiltonian with Symmetries](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Hamiltonian-with-Symmetries)

[f101]: http://chart.apis.google.com/chart?cht=tx&chl=\leftarrow
[f102]: http://chart.apis.google.com/chart?cht=tx&chl=\rightarrow
[f103]: http://chart.apis.google.com/chart?cht=tx&chl=\Longrightarrow
[f104]: http://chart.apis.google.com/chart?cht=tx&chl=\uparrow


[f1]: http://chart.apis.google.com/chart?cht=tx&chl=i=0
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=i=2^L-1
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=\left|0100\right\rangle
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=\left|0001\right\rangle

[f5]: http://chart.apis.google.com/chart?cht=tx&chl=T:n{\rightarrow}\left(n-2^{L-1}{\cdot}n(1)\right)\cdot2%2B{n(1)}
[f6]: http://chart.apis.google.com/chart?cht=tx&chl=n(1)
[f7]: http://chart.apis.google.com/chart?cht=tx&chl=X:n{\rightarrow}2^L-n-1
[f8]: http://chart.apis.google.com/chart?cht=tx&chl=X:n{\rightarrow}2^L-n-1