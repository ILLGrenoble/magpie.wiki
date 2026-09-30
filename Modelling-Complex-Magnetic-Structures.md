[Back to Contents](Home).

In this tutorial, we demonstrate how to model complex magnetic structures in *Magpie* and calculate the dispersion relation.
The final model file that is created here can be found under [demos/magnon_Cu2OSeO3/model.magdyn](https://github.com/ILLGrenoble/takin/blob/master/demos/magnon_Cu2OSeO3/model.magdyn).


## Creating a Complex Model
As an example for modelling complex magnetic structures, we re-create the 
theoretical model of the compound Cu2OSeO3 given by
[(Luo 2020)](https://doi.org/10.1103/PhysRevB.101.144411)
in this tutorial and calculate its dynamics.

The 16 copper atoms in the unit cell form four effective tetrahedral clusters with spin 1,
as shown in figure 1 (a), (c), and (d) in [(Luo 2020)](https://doi.org/10.1103/PhysRevB.101.144411).

1. In the first step, the spin sites are created using these steps:
   - In the *Magpie* main window select the "Structure" -> "Sites" tab and enter a site
     with the coordinates (0, 0, 0), and |S| = 1.
   - To generate the symmetry-equivalent sites, enter the space group #198 P2_13 in the "Structure" -> "Crystal" tab and click the "Generate" next to the "Create Symmetry-Equivalent Sites" label in the "Sites" tab.

2. Before creating the couplings, it is useful to define a few variables:
   - First, go to the "Structure" -> "Variables" tab to enter the coupling constants from table 1
     in [(Luo 2020)](https://doi.org/10.1103/PhysRevB.101.144411)
     (Note that our order of the DMI vector components is changed with respect
     to the paper because of our choice of the reference couplings in the next step.):
     |Variable | Value    |  |Variable | Value    |
     |---------|----------|--|---------|----------|
     |J1       | -0.58    |  |J2       | -0.93    |
     |D1x      | -0.15    |  |D2x      | 0.16     |
     |D1y      | -0.24    |  |D2y      | 0.1      |
     |D1z      | -0.05    |  |D2z      | 0.36     |

   - It is useful to define variables here, because this way they can be
     used as parameters in a resolution-convolution fit.
     If this flexibility is not needed, hard-coding the constants in the
     "Structure" -> "Couplings" tab works just as well.

3. Finally, we model the couplings between the sites using the following steps:
   - Go to the "Structure" -> "Couplings" tab to generate the interactions between the spin
     sites that are shown in figure 1 (d) of the paper [(Luo 2020)](https://doi.org/10.1103/PhysRevB.101.144411).
   - Enter, for example, an interaction between the site at (0 0.5 0.5)
     and (0.5 0 0.5) using the J1 and D1 constants.
   - Next, enter another interaction between the site at (0 0 0)
     and (0.5 0 0.5) using the J2 and D2 constants.
   - Generate the symmetry-equivalent couplings by clicking the "Generate" button next to the "Create Symmetry-Equivalent Couplings" label.
     This uses the space group #198 P2_13 selected in the "Sample" tab.


## Optional: Python Scripting
Alternatively, example *Python* scripts performing the same steps automatically can be found in the files
- [demos/magnon_Cu2OSeO3/create_model.py](https://github.com/ILLGrenoble/takin/blob/master/demos/magnon_Cu2OSeO3/create_model.py),
- [demos/magnon_Cu2OSeO3/load_model.py](https://github.com/ILLGrenoble/takin/blob/master/demos/magnon_Cu2OSeO3/load_model.py), and
- [demos/magnon_Cu2OSeO3/calc_dispersion.py](https://github.com/ILLGrenoble/takin/blob/master/demos/magnon_Cu2OSeO3/calc_dispersion.py),

where the first script demonstrates the generation of the magnetic structure,
and the second one shows how to load and use an already saved structure.
The third script demonstrates how to plot multiple directions of a dispersion relation.


## Plotting the Dispersion
The dispersion relation can be plotted using the "Dispersion" tab on the right-hand side of the window.
Enter a start and an end (hkl) coordinate as well as the number of points ("Q Count") to plot a specific branch.
The thickness of the line corresponds to the value of the spin-spin correlation function.
It can be adjusted using the "Weight Scale", "Min. Weight" and "Max. Weight" fields.

The Hamiltonian as well as the spin-spin correlation matrices of individual Q points of 
the spectrum can be calculated under the "Hamiltonian" tab.

The "Reciprocal Space" -> "Coordinates" tab allows to save start and end (hkl) coordinates to quickly plot 
pre-defined dispersion branches.


## Troubleshooting
  - If you get the error "No couplings could be generated" click the "Calculate"
    button first or ensure that "Automatically Calculate" is enabled in
    the "Calculation" menu.
  - If you do not see anything in the dispersion plot, try setting "Max. Weight"
    to a lower value in order to clamp diverging spin-spin correlation factors at (000).


## References
(Luo 2020) [Y. Luo, _et al._, Phys. Rev. B **101**, 144411 (2020), DOI: 10.1103/PhysRevB.101.144411](https://doi.org/10.1103/PhysRevB.101.144411), also available [here](https://arxiv.org/abs/2002.06283).
