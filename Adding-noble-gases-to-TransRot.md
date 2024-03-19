We are grateful to William Wang (The Lawrenceville School, NJ) for completing and sharing this implementation and case study for the TransRot community.

This case study implements and demonstrates the OPLS-AA Lennard-Jones parameters for clusters which include one or more noble gas atoms. For rare gas atoms, the OPLS-AA model uses the famous Lennard-Jones equation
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

|   Element  | $C_{ij}$  $\mathrm{(kcal\times Å^{6})/mole}$ | $D_{ij}$ $\mathrm{(kcal\times Å^{12})/mole}$|
|-----------:|-------------------|---------------------------|
|     He     |       22.30771482      |         6220.426757            |  
|     Ne     |       127.4024728      |         58809.38436            |
|     Ar     |       1447.871451      |         2240628.193            |
|     Kr     |       2872.422947      |         6506950.779            |
|     Xe     |       6430.078987      |         23871775.86            |

The resulting interaction potentials are shown below in Figure 1.

**Figure 1. OPLS-AA Lennard-Jones interaction potentials (kcal/mole) as a function of interparticle distance (Å) for the noble gases.**

![Fig1_87](https://github.com/steventopper/TransRot/assets/90566086/0ba023f6-4e66-4d85-a445-7efd2e975c99)


Key: red=He, blue=Ne, green=Ar, purple=Kr, yellow=Xe.

These parameters and atom types were added to the dbase.txt file as shown below. Note that each atom is initially placed at the origin (0,0,0) . For other particles the collision radius may have to be estimated from the structure or the potential model, but here the OPLS-AA values of $\sigma$ are conveniently provided. We note that this parameter is only used in the initial placement of cluster atoms and can be adjusted quite a bit without affecting the final outcome. Average atomic masses are used in each case, but individual isotope masses could alternately be used.

**Figure 2: Addition of rare gas atom types and parameters to the dbase.txt file**

![image](https://github.com/steventopper/TransRot/assets/90566086/4202c99c-3cbc-4cb3-b635-2e6ed1beae00)


Simulations using the Lennard-Jones parameters were conducted in TransRot to determine minimum energy structures of pure noble gas clusters having 2 to 6 atoms. THis was done in order to compare the cluster structures and their energies to predictions by [Hoare and Pal](https://www.tandfonline.com/doi/abs/10.1080/00018737100101231), which are tabulated in the [Cambridge Energy Landscape Database](http://doye.chem.ox.ac.uk/jon/structures/LJ/tables.150.html). The energies and point groups of these clusters are given in Table 3.

**Table 3. Literature Values for Energies of Minimum-Energy Cluster Structures**  

|   Cluster size | Energy ($\epsilon$) | Point Group |
|-----------:|-------------------|----------------------|
|     2 atoms    |        -1.000000      |  $D_{\infty h}$ |
|     3 atoms     |       -3.000000      |  $D_{3h}$ |
|     4 atoms     |       -6.000000      |  $T_{d}$ |
|     5 atoms     |       -9.103852      |  $D_{5h}$ |
|     6 atoms     |      -12.712062      |  $O_{h}$ |


Runtime configurations and the dbase.txt file are provided below. Four simulations were conducted for each single-atom cluster on a personal computer. The initial annealing temperature was generally set to 150K, based on the [melting point of xenon](https://www.ncbi.nlm.nih.gov/books/NBK540997/). Only helium clusters had their initial annealing temperature set to 25K, which was necessary due to helium's far weaker intermolecular forces. The box size parameter was set to $10\text{Å}$ for all systems to account for the larger 6-atom clusters. For comparison, TransRot outputs were converted into units of $\epsilon$ by dividing each final cluster energy by the original $\epsilon$ value in kcal/mole. 

**Figure 3: Example - Annealed $\mathrm{Xe}_6$ Cluster Structure and Energy**

![image](https://github.com/steventopper/TransRot/assets/90566086/f4688265-da5f-4917-85e2-872dfe84cda9)

Optimized $\mathrm{Xe}_6$ cluster visualized in Avogadro. 

![image](https://github.com/steventopper/TransRot/assets/90566086/9d897bc2-c999-457f-9c7b-2c83a9d4d5a2)

The results of the study are shown below. 

| Element | Cluster size | Energy (kcal/mol) | Energy ($\epsilon$)| % Deviation |
|--------:|--------------|-------------------|-------------------|-------------------|
|He | 2 | -0.020000 | -1.00000 | 0.0000 |
|   | 3 | -0.060000 | -2.99994 | 0.0002 |
|   | 4 | -0.119990 | -5.99522 | 0.0080 |
|   | 5 | -0.182050 | -9.10249 | 0.0149 |
|   | 6 | -0.255991 | -12.79953 | 0.6881 |
|Ne | 2 | -0.069000 | -1.000000 | 0.0000 |
|   | 3 | -0.207000 | -2.999996 | 0.0001 |
|   | 4 | -0.413976 | -5.999650 | 0.0058 |
|   | 5 | -0.628053 | -9.102218 | 0.0180 |
|   | 6 | -0.876846 | -12.707920 | 0.0326 |
|Ar | 2 | -0.233900 | -1.000000 | 0.0000 |
|   | 3 | -0.701700 | -2.999998 | 0.0001 |
|   | 4 | -1.403319 | -5.999655 | 0.0057 |
|   | 5 | -2.129259 | -9.103289 | 0.0062 |
|   | 6 | -2.972871 | -12.710008 | 0.0162 |
|Kr | 2 | -0.317000 | -1.000000 | 0.0000 |
|   | 3 | -0.951000 | -2.999999 | 0.0001 |
|   | 4 | -1.901978 | -5.999932 | 0.0011 |
|   | 5 | -2.885681 | -9.103094 | 0.0083 |
|   | 6 | -4.028944 | -12.709601 | 0.0194 |
|Xe | 2 | -0.433000 | -1.000000 | 0.0000 |
|   | 3 | -1.299000 | -2.999999 | 0.0000 |
|   | 4 | -2.597944 | -5.999870 | 0.0022 |
|   | 5 | -3.941667 | -9.103158 | 0.0076 |
|   | 6 | -5.503664 | -12.710541 | 0.0120 |


**(IN PROGRESS)**

