Welcome to the PMFPredictor-Toolkit wiki! This is a work in progress and will be expanded as time permits. For now, please view the README file contained in the repository for a quick overview and the PMFPredictor-quickstart.pdf document for more details in common tasks.


 # Installation
The PMFPredictor Toolkit is written almost entirely in Python and presently requires the following libraries: NumPy, SciPy, Tensorflow, Matplotlib, Pandas and Sk-learn, with keras_nlp imported but not presently used. Pre-trained models can be downloaded from the most recent Zenodo repository, currently:
[10.5281/zenodo.7303624](https://zenodo.org/record/7303624#.Y3NZpb7P2RQ)

One-line install:
pip3 install keras_nlp matplotlib numpy pandas PySide6 scikit_learn scipy tensorflow tensorflow_probability


# Common tasks

### Adding a new molecule
This is relatively straightforward and described in the README. If you're happy using default settings, edit Structures/ChemicalDefinitions.csv and append your molecule(s) following the existing examples: an ID tag, a SMILES code, the total charge and a brief comment, then run "python3 ACPYPE2CSV/ChemicalFromACPYPE.py -s 1" to generate structures for all of these. Next run "python3 GenerateChemicalPotentials.py" followed by "python3 HGExpandChemicalPotential.py" and your molecule is ready for prediction. Or use the GUI tab to add the SMILES code and a description to automatically update the ChemicalDefinitions file, then run the "Generate missing chemical structures" to call ACPYPE for all new chemicals, "Generate chemical potentials" to calculate potential files, "Generate chemical potential expansions" to convert these to the form needed for the prediction.

### Adding a new surface
It is recommended to use the GUI to add structures for this to make sure the surface is properly defined, especially if you're importing multiple structures generated using CHARMM-GUI Nanomaterial Modeller. The target directory is the base one with the string of numbers and must contain GROMACS output. The generated planar slabs should usually be at least 30 x 30 x 15 Angstrom. Cylinders of base diameter other than 1.5 nm will likely have unpredictable results but are not a priori excluded. Once added, run "Generate surface potentials" and then "Generate surface potential expansions". Note that surface potentials may take several hours to generate and the toolkit GUI may seem to be frozen in this time. As an alternative, you can manually run the GenerateSurfacePotentials.py script via the command line. This is recommended if you have multiple structures to add as you can use the "-s" and "-i" arguments to run multiple non-overlapping instances in separate terminal windows:
Window 1:
python3 GenerateSurfacePotentials.py -s 5 - i 0

Window 2:
python3 GenerateSurfacePotentials.py -s 5 - i 1

...

Window 5:
python3 GenerateSurfacePotentials.py -s 5 - i 4

Or more generally, with "-s" set to the number of instances and "-i" spanning 0 to s-1. If you're doing this, make sure to re-run GenerateSurfacePotentials.py with no arguments after to fix the SurfaceOffset file, as this will keep getting overwritten by the different instances.


### Generating PMFs
Once you're happy with the set of surfaces and chemicals, you can update the library of generated PMFs. This requires a working Tensorflow installation and usually takes a few minutes for each ensemble member, plus extra time for final averaging and figure generation. Assuming you've generated all the required potentials, the "Generate PMFs" button will call the BuildPredictedPMFs.py for the bootstrap ensemble for all combinations of surface and chemical, or you can manually run the BuildPredictedPMFs.py script via the command line for more control. Either way, this generates the set of PMFs for each ensemble member, averages them, selects out the set for UnitedAtom and generates figures for manual review.

### Post-processing
The CalcEAdsSet.py script scans all generated PMFs and calculates binding energies for each of these, plus average binding energies and the standard deviation of these, saving all results to a file and comparing to metadynamics if available. 
 

# Are my PMFs reliable?
* Check the generated figures - this shows the predicted average PMF as a blue line and each individual predicted PMF as a set of translucent black lines. If these are all clustered together then this means that the prediction is stable across different training sets.
* Check the adsorption energies - again, if these are clustered around the average (low standard deviation from CalcEAdsSet.py) they are likely consistent.
* Is your chemical/surface close to those in the training set? If so it's likely to be more reliable. Check it against the closest matching pre-existing PMFs.
* Highly charged surfaces tend to have weaker adsorption due to more strongly adsorbed water. This isn't an iron-cast rule, but tends to be the case. Note that no charged metal surfaces have yet been added to the training set, if you have one of these then running at least one metadynamics simulation is highly advised because this is an odd combination of high vdW interaction and high charge interaction.

