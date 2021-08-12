Let's comment on building the `IsingModel_disorder` model (the constructor works similarly to the case with symmetries with few simplifications):

In the `main.cpp` file an instance is created using unique pointers:

`std::unique_ptr<IsingModel> Model(new IsingModel_disorder(L, J, g, h, disorder_stregth));`

In the constructor the values of the variables are assigned with the system size as

`this->N = (u64)std::pow(2, L);`

, then we set the neighbors for each site

`set_neighbors()`

where we simply check the boundary conditions, for instance for PBC we write `nearest_neighbor[j=0,..,L-2]=j+1` and `nearest_neighbor[L-1]=0`. For OBC we omit set the neighbor for the last site as -1 to omit correlations between the last and first site.

Lastly we generate the hamiltonian matrix

`hamiltionian()`

described here: [The Hamiltonian](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Hamiltonian-with-Disorder)


### [![f104] Model with disorder](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Disordered-perpendicular-field) 
### [HOME](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [![f102] Hamiltonian with disorder](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Hamiltonian-with-disorder)

[f101]: http://chart.apis.google.com/chart?cht=tx&chl=\leftarrow
[f102]: http://chart.apis.google.com/chart?cht=tx&chl=\rightarrow
[f103]: http://chart.apis.google.com/chart?cht=tx&chl=\Longrightarrow
[f104]: http://chart.apis.google.com/chart?cht=tx&chl=\uparrow