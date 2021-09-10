The random number generator is included in the class `randomGen`, which is then put into the model to maintain the consistent generator, with the Xorshiro256 method based on [Xorshiro](https://prng.di.unimi.it/).

By default the seed for the random algorithm generated for Xoshiro is generated as:

`uint64_t SeedInit(uint64_t n) const
	{
		uint64_t z = (n += 0x9e3779b97f4a7c15);
		z = (z ^ (z >> 30)) * 0xbf58476d1ce4e5b9;
		z = (z ^ (z >> 27)) * 0x94d049bb133111eb;
		return z ^ (z >> 31);
	}`

then to generate any random value we use either `std::uniform_real_distribution<double>(_min, _max)(engine)` or `std::uniform_real_distribution<uint64_t>(_min, _max)(engine)`, where

`engine = XoshiroCpp::Xoshiro256PlusPlus(this->SeedInit(seed));`

is the Xoshiro generated engine for random variables.

To create a whole vector of random variables we use the function `arma::vec create_random_vec(uint64_t N, double h = 1.0)`, which returns an Armadillo vector filled (starting from the middle) with random variables with magnitude inbetween [-h, h].

### [![f104] Introduction](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Introduction)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [![f103] Basis creation](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/Model-basics-and-basis-build)
### [![f101] User Interface](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki/User-interface)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [HOME](https://github.com/makskliczkowski/Transverse_Ising_ETH/wiki)


[f101]: http://chart.apis.google.com/chart?cht=tx&chl=\leftarrow
[f102]: http://chart.apis.google.com/chart?cht=tx&chl=\rightarrow
[f103]: http://chart.apis.google.com/chart?cht=tx&chl=\Longrightarrow
[f104]: http://chart.apis.google.com/chart?cht=tx&chl=\uparrow