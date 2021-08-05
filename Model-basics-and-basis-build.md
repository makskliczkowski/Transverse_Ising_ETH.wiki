To write any Hamiltonian on the computer we need to find a representation of basis states. For any spin model it is very easy as we have only two options on each site: an up spin ![f1] and down spin ![f2]. Therefore it is straightforward as binary numbers do the trick. Namely, we assign

![f1]=![f3] and ![f2]=![f4]

In other words some basis state is written as: 

![f5]

This representation allows us to organize the Hilbert space, where the k-th state is the number k written in binary code of length L (the length of the 1D chain in the model: important as for instance for L=8 the number 3 is written as 0000011). To jump between binary and decimal format the functions 

`int_to_binary(u64 idx, std::vector<bool>& vec)`

and 

`binary_to_int(vector<bool>& vec)`

are used. The former one takes the index `idx` in the Hilbert space and writes in the vector `vec` its binary representation on L bits (the number L is globally defined for the class instance). The latter is then simply taking a binary vector `vec` and returns its decimal form.


### [Introduction ![f101] ](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Introduction) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [HOME](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [![f102] Model with Symmetries](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Symmetries)

[f101]: http://chart.apis.google.com/chart?cht=tx&chl=\leftarrow
[f102]: http://chart.apis.google.com/chart?cht=tx&chl=\rightarrow
[f103]: http://chart.apis.google.com/chart?cht=tx&chl=\Longrightarrow
[f104]: http://chart.apis.google.com/chart?cht=tx&chl=\uparrow

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\left|\uparrow\right\rangle
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=\left|\downarrow\right\rangle
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=\left|1\right\rangle
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=\left|0\right\rangle
[f5]: http://chart.apis.google.com/chart?cht=tx&chl=\left|11001100...\right\rangle=\left|\uparrow\uparrow\downarrow\downarrow\uparrow\uparrow\downarrow\downarrow...\right\rangle