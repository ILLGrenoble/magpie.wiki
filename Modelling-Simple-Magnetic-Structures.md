[Back to Contents](Home).

In this tutorial, we demonstrate how to model a simple magnetic structure in *Magpie* and calculate the dispersion relation.
The final model file that is created here can be found under
- [examples/antiferromagnetic_chain.magpie](https://github.com/ILLGrenoble/magpie/blob/main/examples/antiferromagnetic_chain.magpie) and 


## Creating the Model
To demonstrate the basic functionality of *Magpie*,
we create a simple one-dimensional antiferromagnetic spin chain.

1. In the first step, one magnetic site is placed:
   - In the *Magpie* main window select the "Structure" -> "Sites" tab and enter an a site
     with the coordinates (0, 0, 0), and |S| = 1 and a name for the site, for example "spin".

2. Next we create the couplings, which will generate the spin chain:
   - Go to the "Structure" -> "Couplings" tab and enter an interaction between the site
     and the corresponding one in the next cell using the parameters:  
     Site 1 = "spin", Site 2 = "spin" (where "spin" is the name of the site that was chosen above), Cell Δx = 1, Cell Δy = 0 Cell Δz = 0, J = 0.5.
   - If you wish to see more sites in the chain, you can add more couplings having J = 0, e.g.:  
     Site 1 = "spin", Site 2 = "spin", Cell Δx = -1, -2, 2, ..., Cell Δy = 0 Cell Δz = 0, J = 0.

3. Since the structure's magnetic unit cell is twice the size of its nuclear one, enter the following ordering vector:  
   Oh = 0.5, Ok = 0, Ol = 0.

4. Clicking on "View..." shows a 3-d representation of the magnetic sites and their couplings.


## Optional: Python Scripting
Instead of using the graphical user-interface, the same model can also be created via a *Python* 
scripting interface. A full example script can be found in the file 
[demos/magnon_afm/calc.py](https://github.com/ILLGrenoble/takin/blob/master/demos/magnon_afm/calc.py).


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
