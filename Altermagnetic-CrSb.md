[Back to Contents](Home).

In this tutorial, we demonstrate how to model a magnetic structure and assign exchange constants based on the couplings' symmetry.

As example we re-create the theoretical model of the altermagnetic compound CrSb given by
[(Zhang 2025)](https://doi.org/10.1103/PhysRevB.111.174451)
in this tutorial and calculate its dynamics.


## Crystal and Atom Positions
1. First, we enter the crystal parameters:
   - In the *Magpie* main window select the "Structure" -> "Crystal".
   - Enter the lattice constants and angles for the hexagonal lattice:  
     a = b = 4.13 Å, c = 5.45 Å;  
     α = β = 90°, γ = 120°.
   - Enter space group #194.
2. Next, the magnetic sites are created using these steps:
   - In the *Magpie* main window select the "Structure" -> "Sites" tab and enter a site
     with the coordinates (0, 0, 0), spin direction S = [0, 0, 1], and magnitude |S| = 1.5.
   - To generate the symmetry-equivalent sites, click the "Generate" next to the "Create Symmetry-Equivalent Sites" label in the "Sites" tab.
   - Set the spin direction of the second, generated site to S = [0, 0, -1].


## Exchange Terms and Variable Assignment
1. Before creating the couplings, it is useful to define the exchange constants as variables:
   - First, go to the "Structure" -> "Variables" tab to enter the coupling constants from table 1
     in [(Zhang 2025)](https://doi.org/10.1103/PhysRevB.111.174451), name them "J1", "J2", ..., "J12".
2. Finally, we generate all couplings between the sites up to a certain distance using the following steps:
   - Under "Generate Possible Coupling Terms by Distance", enter a maximum distance d = 9 Å, a maximum order of 4, and n = 500 maximum generated couplings.
   - Click the "Generate" button.
   - Assign the J1, J2, ..., J12 constants to the couplings with corresponding symmetry index 1, 2, ..., 12. To do this quickly, select "Structure" -> "Assign Multiple Couplings..." in the menu. For example, enter "J1" in the "J" field, select "Symmetry Index" 1 and click assign. The same has to be done for the other Js.


## Plotting the Dispersion
The dispersion relation can be plotted using the "Dispersion" tab on the right-hand side of the window.
In the panel, enter:
  - a start momentum transfer Q of h = 0, k = 0, and l = 0 
  - and an end Q of h = 0.5, k = 0, and l = 0.5

to see the altermagnetic spin-splitting of the magnon modes.


## References
(Zhang 2025) [Y.-F. Zhang, _et al._, Phys. Rev. B **111**, 174451 (2025), DOI: 10.1103/PhysRevB.101.144411](https://doi.org/10.1103/PhysRevB.111.174451), also available [here](https://arxiv.org/abs/2503.12920).
