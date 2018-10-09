It is possible to download the source code of alphaBetaLab version 1.0.0 form the site https://github.com/menta78/alphaBetaLab/releases.


To run alphaBetaLab, it is necessary to install it in python2.7 as a library. The easiest way to accomplish this is using anaconda, a custom installation of python, independent from the one installed in the operating system, with many preinstalled scientific packages.

The installation process illustrated below has been tested on Linux Ubuntu and Linux CentOS. It should work in any unix-like OS supported by anaconda, like macOS. In Windows, the same installation process should work if the OS has the Windows Subsystem for Linux (WSL, https://docs.microsoft.com/en-us/windows/wsl/about) installed. In Windows, alphaBetaLab can also work with the Windows version of anaconda. However, in this case the user will need to use the DOS console instead of bash.

Anaconda installer can be downloaded from
https://www.anaconda.com/download/#linux .
Once anaconda is installed, for example in /myanaconda, we need to install a few dependencies:
$ /myanaconda/bin/conda install -c scitools shapely=1.5 basemap=1.0 netcdf4=1.2 proj4=4.9
The code has been tested using the specific package versions listed in the command line above.
Assuming that we unzipped alphaBetaLab in /home/myuser/src/alphaBetaLab, we can verify that the dependencies are correctly installed with these commands:
$ cd /home/myuser/src/alphaBetaLab/alphaBetaLab; /myanaconda/bin/python -m unittest test.testAbIntegrity
The test should run for some time, and if the setup of python is correct the final line of the standard output should be “OK”. Now we are ready to install alphaBetaLab:
$ cd /home/myuser/src/alphaBetaLab/; /myanaconda/bin/python setup.py install
For the interested user, the command to launch all the unittest is:
$ cd /home/myuser/src/alphaBetaLab/; /myanaconda/bin/python -m unittest discover -s test -p test*.py
