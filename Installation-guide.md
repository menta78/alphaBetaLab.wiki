alphaBetaLab 1.0.0 comes as a python2.7 library, and can be used in any operating system fully supported by python (e.g. Linux, MacOSX, Windows). Running alphaBetaLab on large domains can be computationally expensive, and the required time can be significantly reduced by running parallel. It is therefore preferable to install it on multicore workstations.

It is possible to download the source code of alphaBetaLab version 1.0.0 form the site https://github.com/menta78/alphaBetaLab/releases.

To run alphaBetaLab, it is necessary to install it in python2.7 as a library. The easiest way to accomplish this is using miniconda, a custom installation of python, independent from the one installed in the operating system.

The installation process illustrated below has been tested on Linux Ubuntu and Linux CentOS. It should work in any unix-like OS supported by miniconda, like macOS. In Windows, alphaBetaLab can work with the Windows version of miniconda. However, in this case the user will need to use the DOS console instead of bash.

The miniconda installer can be downloaded from
https://conda.io/miniconda.html ,
where also the installation instructions are provided.

Once miniconda is installed, for example in /myminiconda, we need to install a few dependencies. We can accomplish this with the command

*$ /myminiconda/bin/conda install -c conda-forge shapely=1.5 matplotlib=1.5.1 basemap=1.0.7 netcdf4=1.2 numpy=1.11 scipy=0.17* .

Assuming that we unzipped alphaBetaLab in /home/myuser/src/alphaBetaLab, we can verify that the dependencies are correctly installed with these commands:

*$ cd /home/myuser/src/alphaBetaLab/alphaBetaLab; /myminiconda/bin/python -m unittest test.testAbIntegrity* .

The test should run for some time, and if the setup of python is correct the final line of the standard output should be “OK”. Now we are ready to install alphaBetaLab:

*$ cd /home/myuser/src/alphaBetaLab/; /myminiconda/bin/python setup.py install* .
