We are grateful to William Wang (The Lawrenceville School, NJ) for volunteering to complete this case study and provide this implementation for the TransRot community.

This case study provides the OPLS-AA Lennard-Jones TransRot parameters for clusters which include one or more noble gas atoms. For rare gas atoms, the OPLS-AA model uses the famous Lennard-Jones equation
$$U_{\mathrm{LJ}}(r_{ij})=4 \epsilon\left[\left(\frac{\sigma}{r_{ij}}\right)^{12}-\left(\frac{\sigma}{r_{ij}}\right)^6\right]$$
where $r_{ij}$ is the distance between any two atoms, $\sigma$ is the distance at which the potential is zero, and $\epsilon$ is the well depth (see Figure 1 below). 

The ($\epsilon$, $\sigma$) values were taken from [the OPLS-AA parameters document](https://dasher.wustl.edu/tinker/distribution/params/oplsaa.prm) provided by the [TINKER](https://dasher.wustl.edu/tinker/) molecular modeling project. The file provides $\epsilon$ in $\mathrm{kcal/mole}$ and $\sigma$ in Å, which are the same units required by TransRot; these are provided below in Table 1.


**Table 1. TINKER OPLS-AA Noble Gas Parameters**

|   Element      |$\sigma$ (Å) | $\varepsilon$ (kcal/mole) |
|-----------:|-------------------|---------------------------|
|     He     |       2.5560      |         0.0200            |  
|     Ne     |       2.7800      |         0.0690            |
|     Ar     |       3.4010      |         0.2399            |
|     Kr     |       3.6240      |         0.3170            |
|     Xe     |       3.9350      |         0.4330            |


However, as explained in the README, TransRot utilizes an alternate form of the equation:
$$U_{\mathrm{LJ}}(r_{ij}) =\frac{D_{ij}}{{r_{ij}}^{12}}-\frac{C_{ij}}{{r_{ij}}^6}$$
where ($C_{ij}$, $D_{ij})$ are parameters for the system of interest (all other TransRot parameters are equal to zero here). These parameters have units of $\mathrm{(kcal\times Å^{6})/mole}$ and $\mathrm{(kcal\times Å^{12})/mole}$, respectively. Fortunately, $\epsilon$ and $\sigma$ are easily converted to the new parameters through the relationships $C_{ij}=4\epsilon\sigma^{6}$ and $D_{ij}=4\epsilon\sigma^{12}$. 

**Table 2. TransRot-ready TINKER OPLS-AA Noble Gas Parameters**

|   Element  | $C_{ij}$ | $D_{ij}$ |
|-----------:|-------------------|---------------------------|
|     He     |       22.30771482      |         6220.426757            |  
|     Ne     |       127.4024728      |         58809.38436            |
|     Ar     |       1447.871451      |         2240628.193            |
|     Kr     |       2872.422947      |         6506950.779            |
|     Xe     |       6430.078987      |         23871775.86            |

The resulting interaction potentials are shown below in Figure 1.

Figure 1. OPLS-AA Lennard-Jones interaction potentials for the noble gases.

![Fig1_87](https://github.com/steventopper/TransRot/assets/90566086/0ba023f6-4e66-4d85-a445-7efd2e975c99)



**(IN PROGRESS)**

