It is possible to download the source code of alphaBetaLab version 1.0.0 form the site https://github.com/menta78/alphaBetaLab/releases.

To run alphaBetaLab, it is necessary to install it in python2.7 as a library. The easiest way to accomplish this is using miniconda, a custom installation of python, independent from the one installed in the operating system.

The installation process illustrated below has been tested on Linux Ubuntu and Linux CentOS. It should work in any unix-like OS supported by miniconda, like macOS. In Windows, alphaBetaLab can work with the Windows version of miniconda. However, in this case the user will need to use the DOS console instead of bash.

The miniconda installer can be downloaded from
https://conda.io/miniconda.html ,
where also the installation instructions are provided.

Once miniconda is installed, for example in /myminiconda, we need to install a few dependencies. We can accomplish this with the command

*$ /myminiconda/bin/conda install -c conda-forge shapely=1.5 matplotlib=1.4 basemap=1.0 netcdf4=1.2 proj4=4.9 scipy*

The code has been tested using the specific package versions listed in the command line above.
Assuming that we unzipped alphaBetaLab in /home/myuser/src/alphaBetaLab, we can verify that the dependencies are correctly installed with these commands:
$ cd /home/myuser/src/alphaBetaLab/alphaBetaLab; /myminiconda/bin/python -m unittest test.testAbIntegrity
The test should run for some time, and if the setup of python is correct the final line of the standard output should be “OK”. Now we are ready to install alphaBetaLab:
$ cd /home/myuser/src/alphaBetaLab/; /myminiconda/bin/python setup.py install
For the interested user, the command to launch all the unittest is:
$ cd /home/myuser/src/alphaBetaLab/; /myminiconda/bin/python -m unittest discover -s test -p test*.py
