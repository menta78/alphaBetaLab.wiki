# Sample script for regular grids
An example of script running alphaBetaLab on regular meshes can be found in
/alphaBetaLabGitRepo/examples/ww3/regularMesh/bathyAndObstructionsCaribbean/obstFileBuilder.py

The first line of such script imports the module numpy for vector computation:

    import numpy as np

The subsequent 2 lines import the components of alphaBetaLab used in this example:

    from alphaBetaLab.abOptionManager import abOptions
    from alphaBetaLab.abEstimateAndSave import abEstimateAndSaveRegularEtopo1, regularGridSpecWW3

Follows the definition of the spectral mesh:

    dirs = np.linspace(0, 2*np.pi, 25)
    nfreq = 25
    minfrq = .04118
    frqfactor = 1.1
    freqs = [minfrq*(frqfactor**i) for i in range(1,nfreq + 1)]

Then the spatial grid is defined:

    gridname = 'g_glb150'
    maskFilePath = gridname + '.mask'
    regularGridSpec = regularGridSpecWW3(
            xmin= -180, ymin=-70,
            dx=1.5, dy=1.5,
            nx=240, ny=94,
            maskFilePath=maskFilePath)

# Sample script for triangular grids