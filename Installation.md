
You can obtain UniDAM source code from <https://github.com/minzastro/unidam>.

UniDAM requirements:
--------------------

UniDAM runs on Python version 3.6 and above. Earlier Python3 versions are not tested. Python 2.7 is no longer supported.

**Dependencies:**
* python-devel package
* ConfigParser
* matplotlib
* numpy (with -devel package for f2py use)
* simplejson
* astropy
* scipy
* argparse
* healpy (for data preparation)
* colorlog
* FORTRAN compiler

Building `model_fitter` module
------------------------------

Files `model_fitter.f90` and `Solve_NonLin.f90` contain FORTRAN modules that should be compiled into python extension using f2py tool from numpy. 

Obtaining model file
--------------------

[Download here](https://github.com/minzastro/unidam/releases)
Other model files can produced on request.  
