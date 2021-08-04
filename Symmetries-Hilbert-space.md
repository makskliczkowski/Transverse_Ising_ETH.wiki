Here we present the algorithm to produce the reduced basis!

The constructor of the Ising model with symmetries calles the method `generate_mapping()`, which organizes the iteration over the whole Hilbert space (basically a loop from ![f1] to ![f2]) onto threads as. It defines

`std::vector<std::vector<u64>> map_threaded(num_of_threads);`

`std::vector<std::thread> threads;`

to separate the mapping over threads (to avoid any data race among threads, the mapping is not shared). Then this procedure assigns tasks onto threads:
:

`threads.emplace_back(&IsingModel_sym::mapping_kernel, this, start, stop, ref(map_threaded[t]), t);`

Here each thread is passed a part of the loop and the method `mapping_kernel(start, stop, map_threaded, thread_id)`; it acts within [start,stop) to find representative states in this section and `push_back()` the elements which are kept in the reduced basis. After each threads finishes the `generate_mapping()` method concatenates all the `map_threaded[t]` from each vector to create the whole mapping from the reduced to the original Hilbert space.


Let's dig into the `mapping_kernel(...)` method:

The algorithm iterates overt the original Hilbert space between [start, stop) and calls on each basis state `find_translation_representative(std::vector<bool>& base_vector)` method, which returns the index of the representative state from a translation group (for instance instead of keeping ![f3] the algorithm chooses the state ![f4] for the reduced basis; i.e. the lowest index from translation)



[f1]: http://chart.apis.google.com/chart?cht=tx&chl=i=0
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=i=2^L-1
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=\left|0100\right\rangle
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=\left|0001\right\rangle