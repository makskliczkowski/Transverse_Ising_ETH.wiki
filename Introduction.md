# General usage 

The program is layed out as follows: a general virtual class `IsingModel` containing the most generic methods has two derived classes, one with disorder, the other with symmetries denoted respectively as `IsingModel_sym` and `IsingModel_disorder`. In `main.cpp` tests are performed where you can simply change the name of the class (in the unique pointer) to get the same outcome but for the other model.

Each model has its own hamiltonian creation, as the basis for the model with symmetries is uterly different.

The usage of the interface for parameters set is made to be easily generalized to more complicated spin models. The Transverse Ising Model User Interface (**TIMUI**) is described below:

## TIMUI
Usage: name of executable [options] outputDirectory - in the command line or in the input file

The input can be both introduced with [options] described below or with giving the input directory(which also is the flag in the options)
	[options]:
* -f input file for all of the options : (default none)
* -J spin exchange coefficient : (default 1)
   * directory -- (mode 0) -- from file : set coefficients for different lattice sites seperately
      > file should be prepared giving the system size L in the first line and in the second line the J vector separated by spaces
   * (is numeric) -- (mode 2) -- constant value
   * r -- (mode 1) -- random value 
* -h perpendicular (z-) magnetic field constant : (default 0)
* -g transverse magnetic field (x-) constant : (default 1)
* -w disorder strength : (default 0 - no disorder introduced)
* -L chain length : bigger than 0 (default 8)
* -b boundary conditions : bigger than 0 (default 0 - PBC)
   * 0 -- PBC
   * 1 -- OBC
   * 2 -- ABC
* -m model to be choosen : (default 0 - without symmetries)
   * 0 -- nonsymmetric model - only here the disorder is working
   * 1 -- include symmetries - here the parity flag is also working
* -p include the parity symmetry : workis only in the model with symmetries (1) (default 1 - with parity symmetry)
* -th number of threads to be used for CPU parallelization : depends on the machine specifics, default(1)
* -q quit with help

The parser will be later extended to choose the calculated quantities _ad hoc_, while now it all of them are calculated due to their marginal abundance.

### [HOME](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [![f102] Basis creation](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Model-basics-and-basis-build)
### [![f103] List of model variables](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Main-elements-of-the-code)

[f101]: http://chart.apis.google.com/chart?cht=tx&chl=\leftarrow
[f102]: http://chart.apis.google.com/chart?cht=tx&chl=\rightarrow
[f103]: http://chart.apis.google.com/chart?cht=tx&chl=\Longrightarrow
[f104]: http://chart.apis.google.com/chart?cht=tx&chl=\uparrow