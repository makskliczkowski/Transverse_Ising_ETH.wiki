## Usage description

The user interface abstract class is processed as follows. First of all, the interface includes the `int thread_number` and `int boundary_conditions` model, which shall be incorporated by the parser in order to set them globaly for the models. Then there is a `string saving_dir`, which by default is set to create a results folder and save each of the files there. 

The interface has its own methods to parse the command line or the file as in [Introduction](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Introduction).

`string getCmdOption(const vector<string>&, string option)` looks for the option followed by "-" in the line and processes its value

`void set_option(...)` tries to set the option of arbitrary numeric type and checks the default greater or equal zero option if applicable. Other boundaries on options need to be processed individualy in `virtual void parseModel(int argc, vector<string> argv)`

`void set_default_msg(...)` is a default option setter if the boundaries for an option are not fulfilled and prints the message why is that so. It is based on the `unordered_map<string, string> table` that shall be created for overriden model.

`virtual void make_sim()` is the function responsible for including all the functions needed based on the conditions the user provides

### TIMUI

In the overriden user interface we have all the parameters needed for the parser to be able to process the models (again, see [Introduction](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Introduction)). It also has the functions to `void compare_energies()`, `void compare_matrix_elements()` between disorder and symmetry sectors (checks if the calculations are correct and consistent with one another).

Now, it is also calculating the size scaling of the ETH parameters in `void size_scaling_sym(int k, int p, int x)` and calculates the behaviour on perturbation strengths for information entropy and fidelity in `void fidelity(initializer_list<int> symetries)`. 

The interface also creates the sweep in parameters for symmetries in h and g in `void parameter_sweep_sym(int k, int p, int x, double g, double h)`.

For the future result purposes we are also concentrating on matrix elements statistics for symmetry breaking operators and nonbreaking ones in `void matrix_elements_stat_sym(...)` for creating matrix elements distribution and `void perturbative_stat_sym(...)` to create the distributions after including a small perturbation in the model. 

### [![f104] Introduction](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Introduction)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [![f103] Basis creation](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Model-basics-and-basis-build)
### [![f101] List of Model variables](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Main-elements-of-the-code)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [HOME](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [![f102] Random Numbers](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Random-number-generator)


[f101]: http://chart.apis.google.com/chart?cht=tx&chl=\leftarrow
[f102]: http://chart.apis.google.com/chart?cht=tx&chl=\rightarrow
[f103]: http://chart.apis.google.com/chart?cht=tx&chl=\Longrightarrow
[f104]: http://chart.apis.google.com/chart?cht=tx&chl=\uparrow
