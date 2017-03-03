Overview of the workflow for the current version
================================================

Welcome screen
--------------

At initial run, welcome screen for choosing what to do 

[[https://github.com/FHedin/FittingWizard/blob/master/ressources/scr0.png|alt=fig0]]


MTP parameters from Ab Initio
-----------------------------

### Loading coordinates

First selection in **welcome screen** gives access to the Gaussian optimization procedure, where first a molecule is loaded :

[[https://github.com/FHedin/FittingWizard/blob/master/ressources/scr1.png|alt=fig1]]

### MTP fit

Then after success of the Ab-Initio calculation the user defines initial charges for the atoms, chooses fit parameters and runs the optimization.

[[https://github.com/FHedin/FittingWizard/blob/master/ressources/scr2.png|alt=fig2]]

After a short time a table displays the results :

[[https://github.com/FHedin/FittingWizard/blob/master/ressources/scr3.png|alt=fig3]]

It is then possible to go to the CHARMM fit section by using the bottom right button.

CHARMM fitting procedure
------------------------

From the **Welcome screen** user can access directly to the CHARMM fitting procedure (useful if the previous section was already performed before). Otherwise the screen is the next step reached in the workflow :

[[https://github.com/FHedin/FittingWizard/blob/master/ressources/scr4.png|alt=fig4]]
### Generating input files

Then input files can be generated, and they are displayed in several tabs, and if required the user can review and edit some of those files. When ready the user can submit all the simulations by pressing the bottom right button that will internally call all the required scripts :  

[[https://github.com/FHedin/FittingWizard/blob/master/ressources/scr5.png|alt=fig5]]

### Visualizing output files

If for some reason simulation failed an error window appears where the user can visualize failing output files : 

[[https://github.com/FHedin/FittingWizard/blob/master/ressources/scr6.png|alt=fig6]]

Otherwise at the end of all simulations the user gets a successful run window : 

[[https://github.com/FHedin/FittingWizard/blob/master/ressources/scr7.png|alt=fig7]]

### Obtaining thermodynamic properties

Then output files are parsed for extracting for extracting Temperature, molar mass and number of residues and then the density, Enthalpy of Vaporization and Free Energy of Solvation are estimated :  

[[https://github.com/FHedin/FittingWizard/blob/master/ressources/scr8.png|alt=fig8]]

### Analyze CHARMM output files

All the output files from a given simulation are stored in the **data** directory (it possible to change the path of this directory and its name from the **config_gui.ini** file). By choosing the option **Analyze CHARMM output files** from the main window it is possible to reload existing output files from a subdirectory of **data**. Once loaded the files will bring the user again to the window for obtaining again all the estimated properties.

[[https://github.com/FHedin/FittingWizard/blob/master/ressources/scr17.png|alt=fig17]]

Running a set of CHARMM simulations with altered PAR and TOP files
------------------------------------------------------------------

### Define list of scaling parameters

The third possibility in **Welcome screen** gives the user the possibility to generate a set of scaled PAR and TOP files for CHARMM where the LJ parameters sigma and epsilon are scaled : the user first chooses how many modifications to perform : 

[[https://github.com/FHedin/FittingWizard/blob/master/ressources/scr9.png|alt=fig9]]

Then the user chooses the scaling parameters : 

[[https://github.com/FHedin/FittingWizard/blob/master/ressources/scr10.png|alt=fig10]]

### Save all files and run all simulations

Then it is possible to save all those files an to run all simulations :

[[https://github.com/FHedin/FittingWizard/blob/master/ressources/scr11.png|alt=fig11]]

Generating custom PSF and TOP files using a XYZ file
----------------------------------------------------

The fourth possibility in Welcome screen gives the user the possibility to generate a set of custom topology (TOP,RTF) and structure (PSF) files.

Those files are specifically generated for the studied molecule, using the optimised XYZ coordinates from the Gaussian simulation.

Once generated the files are displayed in a tabs structure so the user still has the possibility to complete the generated files.

[[https://github.com/FHedin/FittingWizard/blob/master/ressources/scr15.png|alt=fig15]]

[[https://github.com/FHedin/FittingWizard/blob/master/ressources/scr16.png|alt=fig16]]

