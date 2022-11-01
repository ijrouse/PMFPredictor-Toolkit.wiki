Welcome to the PMFPredictor-Toolkit wiki! This is a work in progress and will be expanded as time permits. For now, please view the README file contained in the repository for a quick overview.


## Installation
The PMFPredictor Toolkit is written almost entirely in Python and presently requires the following libraries: NumPy, SciPy, Tensorflow, Matplotlib, Pandas and Sk-learn, with keras_nlp imported but not presently used. Pre-trained models can be downloaded from the most recent Zenodo repository, currently:
10.5281/zenodo.7253566

##Common tasks

###Adding a new molecule
This is relatively straightforward and described in the README. If you're happy using default settings, edit Structures/ChemicalDefinitions.csv and append your molecule(s) following the existing examples: an ID tag, a SMILES code, the total charge and a brief comment, then run "python3 ACPYPE2CSV/ChemicalFromACPYPE.py -s 1" to generate structures for all of these. Next run "python3 GenerateChemicalPotentials.py" followed by "python3 HGExpandChemicalPotential.py" and your molecule is ready for prediction. Or use the GUI.

###Adding a new surface
It is recommended to use the GUI for this to make sure the surface is properly defined, especially if you're importing multiple structures generated using CHARMM-GUI Nanomaterial Modeller. The target directory is the base one with the string of numbers and must contain GROMACS output. The generated slabs should usually be at least 30 x 30 x 15 Angstrom. 

