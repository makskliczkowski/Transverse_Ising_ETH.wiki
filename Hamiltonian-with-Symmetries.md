On the one hand creating the mapping is not problematic, however operating within the reduced Hilbert space may be quite tricky as we need to define momentum states (or semi-momentum states with parity symmetry and different k sector). For the purpose of this Wiki we merely describe the algorithm to produce the Hamiltonian matrix elements.

To get the matrix elements of hamiltonian we need to "act" with the matrix H on each of the basis states in the reduced basis. For the diagonal terms (the terms with ![f1]) it is pretty straightforward as the basis states are not changed. Then we simply add 

![f2]

and 

![f3] 



[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\sigma^z_j
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=h\left(b_j-\frac{1}{2}\right)
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=J_j\left(b_j-\frac{1}{2}\right)\left(b_{j%2b1}-\frac{1}{2}\right)