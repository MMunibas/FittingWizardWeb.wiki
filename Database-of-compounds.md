Database of chemical compounds
------------------------------

The fifth possibility in **Welcome screen** (see [[Overview]]) gives access to a database of compounds where the user can obtain experimental values for the density, Enthalpy of vaporization and Free Energy of solvation.

Compounds can be searched by :

-   By name

-   By formula 

-   By SMILES notation 

[[https://github.com/FHedin/FittingWizard/blob/master/ressources/scr12.png|alt=fig12]]
[[https://github.com/FHedin/FittingWizard/blob/master/ressources/scr13.png|alt=fig13]]
[[https://github.com/FHedin/FittingWizard/blob/master/ressources/scr14.png|alt=fig14]]

Details
------------------------------

We provide as an experimental feature the access to a database of mass – density – Enthalpy of Vaporization – Free Energy of solvation, where the user can search for a molecule and get those values for then comparing to results of the CHARMM simulations.

The user can search molecules by name, formula or SMILES notation [Wikipedia details](http://en.wikipedia.org/wiki/Simplified_molecular-input_line-entry_system).

Mass, Density come from [PubChem](https://pubchem.ncbi.nlm.nih.gov/search/), Free Energy by results provided by David Mobley et al. ([Link](http://escholarship.org/uc/item/6sd403pz))

The current database was designed using the [SQL](http://en.wikipedia.org/wiki/SQL) language, see bottom figure for a description of the tables an relationship between them.

The database is accessed either by :

-   As an embedded file provided with the software that is accessed using the [SQLite](http://www.sqlite.org/) software.

-   Or as a [MySQL](http://www.mysql.com/) database that is hosted on a server and then accessed by Local or Internet connection.

The server database is read only, and the local database should be read/write (for the moment only read access is provided), so that the user can easily add new molecules, add missing values, etc...

Ideas of improvements : The user should have the possibility to propose new compounds or new values to the development team, then the online server-hosted database could grow interactively (of course after a checking procedure).

[[https://github.com/FHedin/FittingWizard/blob/master/ressources/db.png|alt=db]]


