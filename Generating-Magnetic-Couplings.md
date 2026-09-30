[Back to Contents](Home).

In this tutorial, we demonstrate how to model a magnetic structure and assign exchange constants based on the couplings' symmetry.

**This tutorial is also available as [video](https://youtu.be/DRu8KEHsevY).**

We re-create the theoretical model of the altermagnetic compound MnTe given by
[(Liu 2024)](https://doi.org/10.1103/PhysRevLett.133.156702)
and calculate its spin dynamics.
The fully worked-out model can be found in the [examples folder](https://github.com/ILLGrenoble/magpie/blob/main/examples/)
in the file [altermagnetic_MnTe.magpie](https://github.com/ILLGrenoble/magpie/blob/main/examples/altermagnetic_MnTe.magpie).


## Crystal and Atom Positions
1. First, we enter the crystal parameters:
   - In the *Magpie* main window select the "Structure" -> "Crystal".
   - Enter the lattice constants and angles for the hexagonal lattice:  
     a = b = 4.01 Å, c = 6.62 Å;  
     α = β = 90°, γ = 120°.
   - Select space group #194.
2. Next, the sites are created using these steps:
   - In the *Magpie* main window select the "Structure" -> "Sites" tab and enter a site
     with the coordinates (0, 0, 0), spin direction S = [0, 1, 0], and magnitude |S| = 2.5.
   - To generate the symmetry-equivalent sites, click the "Generate" next to the "Create Symmetry-Equivalent Sites" label in the "Sites" tab.
   - Set the spin direction of the second, generated site to S = [0, -1, 0].


## Exchange Terms and Variable Assignment
1. Before creating the couplings, it is useful to define the exchange constants as variables:
   - First, go to the "Structure" -> "Variables" tab to enter the coupling constants from table 1
     in [(Liu 2024)](https://doi.org/10.1103/PhysRevLett.133.156702), name them "J1", "J2", "J3", "J10", and "J11".
2. Finally, we generate all couplings between the sites up to a certain distance using the following steps:
   - Under "Generate Possible Coupling Terms by Distance", enter a maximum distance d = 10 Å, a maximum order of 4, and n = 200 maximum generated couplings.
   - Click the "Generate" button.
   - Assign the J1, J2, J3, J10, and J11 constants to the couplings with corresponding symmetry index 1, 2, ..., 11. To do this quickly, select "Structure" -> "Assign Multiple Couplings..." in the menu. For example, enter "J1" in the "J" field, select "Symmetry Index" 1 and click assign. The same has to be done for the other Js. The constants are given in [(Liu 2024)](https://doi.org/10.1103/PhysRevLett.133.156702) as: 
     |Variable | Value    |  |Variable | Value    |
     |---------|----------|--|---------|----------|
     |J1       | 3.99     |  |J10      | 0.068    |
     |J2       | -0.12    |  |J11      | -0.022   |
     |J3       | 0.47     |  |         |          |


## Plotting the Dispersion
The dispersion relation can be plotted using the "Dispersion" tab on the right-hand side of the window.
In the panel, enter:
  - a start momentum transfer Q of h = 1.67, k = 0, and l = -0.5 
  - and an end Q of h = 1.67, k = 0, and l = 0.5

to see the altermagnetic spin-splitting of the magnon modes.


## Scripting
All the preceding steps can also be executed automatically using *Magpie's* *Python* scripting interface.
An example script can be found [here](https://github.com/ILLGrenoble/magpie/blob/main/examples_py/altermagnetic_MnTe.py).


## References
(Liu 2024) [Z. Liu, _et al._, Phys. Rev. Lett. **133**, 156702 (2024), DOI: 10.1103/PhysRevLett.133.156702](https://doi.org/10.1103/PhysRevLett.133.156702), also available [here](https://arxiv.org/abs/2408.16490).
