As helpful hints occur to us, we'll share them here!

* Don't use the default search parameters for serious work. The code is shipped with a very quick test run that demonstrates its usage. The parameters in the config file MUST be improved for reliability. We have described parameters that we use in our research papers, cited on the man page.
* It is almost always a good idea to use the "finale" option. This will achieve an inefficient, but effective, final geometry optimization.
* A single run may not find the global minimum-energy structure, and this becomes more and more likely as the system gets bigger. It may land on a higher-energy, local minimum. Fortunately, even an ordinary modern personal computer or laptop is more than capable of carrying out many simultaneous annealing calculations. If your CPU has 8 cores with two threads per core (16 threads total), you can run at least 14 calculations at a time without them interfering with one another or with your OS. When we have search parameters that we think are reliable, we run 4-6 sets of 10-20 independent annealing runs each, and look for certain patterns. 
   1. First of all; are multiple runs finding the same structure? If not, there may be an issue with insufficient sampling. 
   2. Second of all; if i. is satisfied, are new lowest-energy structures appearing? If so, run some more sets. If not, run one more set just to be sure.

* As an example, here are 5 energies from 5 simulations of (NH<sub>4</sub>Cl)<sub>4</sub>. These are from the headers of the "Min*.xyz" output files that each run generates. We can see that condition 1. is satisfied already, but also that run #3 found a local minimum. This is a feature of simulated annealing at a finite rate; sometimes the algorithm will land in a local minimum. The degree of repetition in these five runs is nice, but we would probably add at least 15 more runs and make sure that no new minima are being located.

```
cat 2026*/Min* | grep Energy
Energy: -603.714969893 Kcal/mole  4 NH4+ | 4 Cl-
Energy: -603.7149537401517 Kcal/mole  4 NH4+ | 4 Cl-
Energy: -577.7793242899158 Kcal/mole  4 NH4+ | 4 Cl-
Energy: -603.7149746308369 Kcal/mole  4 NH4+ | 4 Cl-
Energy: -603.7149761629904 Kcal/mole  4 NH4+ | 4 Cl-
``` 

 
