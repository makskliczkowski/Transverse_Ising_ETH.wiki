Here we present the algorithm to produce the reduced basis!

The constructor of the Ising model with symmetries calles the method `generate_mapping()`, which organizes the iteration over the whole Hilbert space (basically a loop from i=0 to i=2^L - 1) onto threads as:

`threads.emplace_back(&IsingModel_sym::mapping_kernel, this, start, stop, ref(map_threaded[t]), t);`

Here each thread is passed a part of the loop and the method `mapping_kernel(start, stop, map_threaded, thread_id)`; it acts within [start,stop) to find representative states in this section and `push_back()` the elements which are kept in the reduced basis