HERE DESCRIBE PARSER AND LIST THE MOST GENERAL CLASS FIELDS ETC.

The program is layed out as follows: a general virtual class `IsingModel` containing the most generic methods has two derived classes, one with disorder, the other with symmetries denoted respectively as `IsingModel_sym` and `IsingModel_disorder`. In `main.cpp` tests are performed where you can simply change the name of the class (in the unique pointer) to get the same outcome but for the other model.

Each model has its own hamiltonian creation, as the basis for the model with symmetries is entirely different.




### [HOME](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [![f102] Basis creation](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Model-basics-and-basis-build)
### [![f103] List of model variables](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Main-elements-of-the-code)

[f101]: http://chart.apis.google.com/chart?cht=tx&chl=\leftarrow
[f102]: http://chart.apis.google.com/chart?cht=tx&chl=\rightarrow
[f103]: http://chart.apis.google.com/chart?cht=tx&chl=\Longrightarrow
[f104]: http://chart.apis.google.com/chart?cht=tx&chl=\uparrow