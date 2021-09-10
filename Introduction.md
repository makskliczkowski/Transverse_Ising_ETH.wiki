# General usage 

The program is layed out as follows: a general virtual template class `IsingModel` containing the most generic methods has two derived classes, one with disorder (which is of real type), the other with symmetries (which for now is a complex type for all symmetry sectors) denoted respectively as `IsingModel_sym` and `IsingModel_disorder`. In `main.cpp` tests are performed via inclusion of the general user_interface and you can simply use the already created functions for this task.

Each model has its own hamiltonian creation, as the basis for the model with symmetries is uterly different.

The usage of the interface for parameters set is made to be easily generalized to more complicated spin models. The Transverse Ising Model User Interface (**TIMUI**) is described below:

## TIMUI
Usage: name of executable [options] outputDirectory - in the command line or in the input file

The input can be both introduced with [options] described below or with giving the input directory(which also is the flag in the options)
	[options]:
* -f input file for all of the options : (default none)
* -mu bucket size for ergodic coefficients (default 5)
* -J spin exchange coefficient : (default 1)
* -J0 random spin exchange set in uniform distribution [-J0,J0]

* -h perpendicular (z-) magnetic field constant : (default 0)
* -hs perpendicular (z-) magnetic field constant step: (default 0.0)
* -hn perpendicular (z-) magnetic field constant number: (default 1)

* -g transverse magnetic field (x-) constant: (default 1)
* -gn transverse magnetic field (x-) constant number: (default 1)
* -g0 random transverse field set in uniform distribution [-g0,g0]

* -w disorder strength : (default 0 - no disorder introduced)
* -ws disorder strength step: (default 0.0)
* -wn disorder strength number: (default 1)

* -L chain length : bigger than 0 (default 8)
* -Ls chain length step: bigger equal than 0 (default 0)
* -Ln chain length number: bigger than 0 (default 1)

* -b boundary conditions : bigger than 0 (default 0 - PBC)
   * 0 -- PBC
   * 1 -- OBC
   * 2 -- ABC (to be added in the future)

* -m model to be choosen : (default 0 - without symmetries)
   * 0 -- nonsymmetric model - only here the disorder is working
   * 1 -- include symmetries - here the flags for symmetry sectors are working
* -k translation symetry sector, 0-L, (default 0)
* -x spin flip symmetry sector, +-1 (if applicable) (default 1)
* -p parity symmetry sector, +-1 (if applicable) (default 1)
* -th number of threads to be used for CPU parallelization : depends on the machine specifics, default(1)
* -h quit with help

The parser will be later extended to choose the calculated quantities _ad hoc_, while now all of them are calculated due to their marginal abundance. See [![f105] User interface](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/User-interface)


### [HOME](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [![f102] Basis creation](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Model-basics-and-basis-build)
### [![f103] List of model variables](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Main-elements-of-the-code)
### [![f103] User Interface](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/User-interface)
### [![f103] Random Numbers](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Random-number-generator)

[f101]: http://chart.apis.google.com/chart?cht=tx&chl=\leftarrow
[f102]: http://chart.apis.google.com/chart?cht=tx&chl=\rightarrow
[f103]: http://chart.apis.google.com/chart?cht=tx&chl=\Longrightarrow
[f104]: http://chart.apis.google.com/chart?cht=tx&chl=\uparrow
[f105]: http://chart.apis.google.com/chart?cht=tx&chl=\cdot
