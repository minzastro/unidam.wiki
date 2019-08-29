
You can obtain UniDAM source code from <https://github.com/minzastro/unidam>.

UniDAM requirements:
--------------------

As of now, UniDAM runs on Python2.7 . Python 3.6 version will be released soon.

* python-devel package
* ConfigParser
* matplotlib
* numpy (with -devel package)
* simplejson
* astropy
* scipy
* argparse
* healpy
* skewnorm_boost from <https://github.com/minzastro/skewnorm_boost>
* colorlog

Building `model_fitter` module
------------------------------

Files `model_fitter.f90` and `Solve_NonLin.f90` contain FORTRAN modules that should be compiled into python extension using f2py tool from numpy. 

Obtaining model file
--------------------

[Download here](http://www2.mps.mpg.de/homes/mints/unidam.html)
Other model files are being produced. 
