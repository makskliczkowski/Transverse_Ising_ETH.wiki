The first aim of this study was to test ETH properties of the transverse field quantum Ising model. One of the many properties an ETH-obeying system should have is the decrease of quantum fluctuations in the theromdynamic limit. Therefore the diagonal matrix elements for the operator ![f1] have been plotted using the total hamiltonian with disorder with ![f2] on the left, while the ![f3] symmetry sector for ![f4] is plotted on the right panel:

<img src="https://github.com/makskliczkowski/Transverse_Ising_ETH/blob/main/IsignTransverse_ETH/results/charts%20for%20wiki/sigma_x_scaling.png" height="300"> <img src="https://github.com/makskliczkowski/Transverse_Ising_ETH/blob/main/IsignTransverse_ETH/results/charts%20for%20wiki/liver_g%3D0.81_h%3D1.png" height="300">

The difference in the slope of these plots arises due to the fact, that the ![f1] operator change the symmetry sector, therefore the overlap ![f5] has smaller overlap within the same symmetry sector (the total hamiltonian has all sectors available).

Then one can check whether the difference of the ![f1] operator in consecutive eigenlevels dissappears in the thermodynamic limit, which is a hallmark for the ETH. We have:


<img src="https://github.com/makskliczkowski/Transverse_Ising_ETH/blob/main/IsignTransverse_ETH/results/charts%20for%20wiki/outliers.png" height="350">
<img src="https://github.com/makskliczkowski/Transverse_Ising_ETH/blob/main/IsignTransverse_ETH/results/charts%20for%20wiki/SigmaX_outliers.png" height="350">

where we plotted the average of the aforementioned difference, as well as the maximal differences (denoted as outliers). If all maximal outliers decay exponentially with system size, the system is believed to strongly follow ETH properties. As a side note one can investigate the level spacing in the system, where (given by the random matrix theory) an ergodic system should have GOE distribution of level spacing. On the other hand a localised phase is present with poissonian distribution:

<img src="https://github.com/makskliczkowski/Transverse_Ising_ETH/blob/main/IsignTransverse_ETH/results/charts%20for%20wiki/r_GOE_w%3D1.0.png" height="280">
<img src="https://github.com/makskliczkowski/Transverse_Ising_ETH/blob/main/IsignTransverse_ETH/results/charts%20for%20wiki/r_GOE_w%3D5.0.png" height="280">

In other wirds, small disorder does not break ergodicity (the GOE is present), while strong disorder imply poissonian distribution.

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\sigma^x_0
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=\left(J=1,,J_0=0.2||g=1,,g_0=0||h=0,,w=1\right)
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=\left(k=2{\pi}/L||p=+1||x=+1\right)
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=\left(J=1||g=0.809||h=0.997\right)
[f5]: http://chart.apis.google.com/chart?cht=tx&chl={\langle}n|\sigma^x_0|n\rangle