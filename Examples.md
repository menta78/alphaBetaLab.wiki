# Sample script for regular grids
An example of script running alphaBetaLab on regular meshes can be found in
/alphaBetaLabGitRepo/examples/ww3/regularMesh/bathyAndObstructionsCaribbean/obstFileBuilder.py

The first line of such script imports the module numpy for vector computation:

`import numpy as np` .

The subsequent 2 lines import the components of alphaBetaLab used in this example:

`
from alphaBetaLab.abOptionManager import abOptions
from alphaBetaLab.abEstimateAndSave import abEstimateAndSaveRegularEtopo1, regularGridSpecWW3
`



# Sample script for triangular grids