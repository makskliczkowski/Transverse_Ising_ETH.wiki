For the physical quantities to be measured it is crucial to define operators that are able to achieve the goal. It is then a really tricky part to consider the biggest generalization for that sake. Here, at this time, we have developed 3 types of operators we can generally include into the symmetric Hamiltonian. Those have the syntax of such:

* `friend cpx av_operator(u64 alfa, u64 beta, const IsingModel_sym& sec_alfa, const IsingModel_sym& sec_beta,std::function<std::pair<cpx,v_1d<bool>>(const v_1d<bool>&, std::initializer_list<int>)> op, std::initializer_list<int> sites);` - which calculates the single operators multiplication, on the sites given in an initializer list
* `friend cpx av_operator(u64 alfa, u64 beta, const IsingModel_sym& sec_alfa, const IsingModel_sym& sec_beta, std::function<std::pair<cpx,v_1d<bool>>(const v_1d<bool>&, std::initializer_list<int>)> op);` - which in principle does the same, but calulates the extensive form for single site operators (a sum over each site).
* `friend cpx av_operator(u64 alfa, u64 beta, const IsingModel_sym& sec_alfa, const IsingModel_sym& sec_beta, std::function<std::pair<cpx,v_1d<bool>>(const v_1d<bool>&, std::initializer_list<int>)> op, int corr_len);` - which has the same extensive form, but includes multiplication of single site operators separated by correlation length. Namely, we take the sum over each site and multiply it by the operator working on correlation length further, depending on the boundary conditions.

For that matter, we still have to define just one static local operator of form:

`static std::pair<cpx, v_1d<bool>> op(const v_1d<bool>& base_vec, std::initializer_list<int> sites`

which potentially can change the computational basis state it works on, and returns a complex value. The number of operators that act on the computational basis is limitless and one can add them quite recklessly.

### Apply symmetric overlap for a single basis state

With that developed, we can proceed to applying the formerly constructed operators on the symmetry sectors states. Therefore, the function:

`friend cpx apply_sym_overlap(const arma::subview_col<cpx>& alfa, const arma::subview_col<cpx>& beta, const v_1d<bool>& base_vec,const IsingModel_sym& sec_alfa, const IsingModel_sym& sec_beta, std::function<std::pair<cpx,v_1d<bool>>(const v_1d<bool>&, std::initializer_list<int>)> op, std::initializer_list<int> sites);` 

exists in the first place. It can connect different symmetry sectors by giving the reference to sec_alfa and sec_beta in order to know, which normalisation points and which state values we need to add to the summation. Next we describe how to calculate the single term to sum in the matrix element for two eigenstates. 

#### The methodology of matrix elements

First we find the index in the mapping of a single basis state (that the `beta` consists of) `k`. We then create a lambda function:

`auto get_overlap_sym = [&](const v_1d<bool>& vec_sym, cpx sym_eig)`

which handles the application of an operator on the basis state and potentially changes it returning the value. For a given symmetry it then checks whether the state is changed and makes a pair of new state index in the computational basis and the symmetry eigenvalue. If it is not the case, it tries to find the representative in the corresponding alfa sector(as only those can overlap, because the basis is orthogonal). If such state in that sector doesn't exist, we simply return 0. The existing state adds to the overlap:

`overlap += sym_eig * conj(val_sym_alfa * alfa(idx_sym)) * beta(k) * val_sym_beta;`

where `sym_eig` is an eigenvalue of the symmetry generator, `val_sym_alfa` is the multiplier, which holds for returning to the representative in the alfa sector, from the basis state (the normalisation is also included from both alfa sector and from the beta sector - similarly as in the Hamiltonian elements). Furthermore, we multiply by `beta(k)` and `conj(alfa(idx_sym))` - the index of a representative in the alfa state(if it exists) and by `val_sym_beta`, which is the value the operator returns acting on a basis state. 

As we see, the overlap can be incremented by all of the possible computational basis states, that the symmetry generators create in the semi-momentum states - therefore the loop over all symmetry generators. In the former functions for av_operators, the second loop over all reduced basis states from beta sector is used to check the non-zero overlap with the alfa sector basis state in exactly the manner described above. This way we can include matrix elements of the same sectors and different sectors in the same function. 

From that complexity we can get any operator. 


### [![f104] Model with Symmetries](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Symmetries)
### [Hamiltonian ![f101]](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Hilbert-space-with-Symmetries) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [HOME](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 
[![f102] Model with disorder](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Disordered-perpendicular-field)

[f101]: http://chart.apis.google.com/chart?cht=tx&chl=\leftarrow
[f102]: http://chart.apis.google.com/chart?cht=tx&chl=\rightarrow
[f103]: http://chart.apis.google.com/chart?cht=tx&chl=\Longrightarrow
[f104]: http://chart.apis.google.com/chart?cht=tx&chl=\uparrow

