The original version of this page is [here](https://research-engine.appspot.com/5771240702738432/writings/5637036128075776)

Installation
============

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

Input data
==========

Model file
----------

Model file contains a set of stellar models (so far only from PARSEC, other are in development).
Model file is a FITS file that contains two tables.
An example of the structure is given below:
```
No.    Name      Ver    Type      Cards   Dimensions   Format
  0  PRIMARY       1 PrimaryHDU       5   ()      
  1  parsec_models.fits    1 BinTableHDU     40   2871540R x 14C   [E, E, E, E, E, E, E, E, E, E, E, E, I, E]   
  2                1 BinTableHDU     10   177R x 1C   [E]   
```

Columns in the first `BinTableHDU` are arbitrary, except the last two, which should be stage label (integer) and model weight (float). In the current version the columns are:
.....
The second `BinTableHDU` contains log(age) grid used in the first table.

Input file
----------

Configuration file
------------------

For the configuration we use Python's `configparser` module standard.

### Section `general`
* `model_file` - path to the model file (relative or absolute).
* `dump_pdf` - if True, two .dat files will be produced (TODO:naming), containing stacked log(age) PDF and 2D log(age)-distance modulus PDF for all stars from the input file. (Default: False)
* `model_columns` - 
* `fitted_columns`
* `band_columns` - comma-separated list of frequency bands that will be used. These band names should be present in the model file column list. In the input file for each band B there should be two columns: `Bmag` for observed magnitude and `e_Bmag` for its uncertainty. 
* `parallax_known` - if True, parallax and extinction are assumed to be known. In this case `parallax` and `extinction` sections should be present.
* `max_param_err` - range of acceptable models (in number of sigmas). Setting too high value will hardly change the result, but will require much more computations (on the order of max_param_err^model_columns) (Default: 4)
* `distance_prior` - 0: no prior, 1: volume correction (Default: 1)
* `use_magnitudes` - Use L_sed to derive p_w for models.
* `allow_negative_extinction` - if False, only positive extinctions are used. If the optimal solution requires negative extinction values, we set extinction to zero and re-calculate L_sed accordingly.

### Sections `parallax` and `extinction` (optional)
Both sections should contain:

* `column` - name of the column in the input file that contains parallax (in arcsec) or extinction in 2MASS K-band (in mag)
* `err_column` - name of the column in the input file that contains the uncertainty of above value.

Running UniDAM
==============

```
>./unidam_runner.py --help
usage: unidam_runner.py [-h] -i INPUT [-o OUTPUT] -c CONFIG [--id ID] [-d]
                        [-p]

Tool to estimate distances to stars.

optional arguments:
  -h, --help            show this help message and exit
  -i INPUT, --input INPUT
                        Input file name
  -o OUTPUT, --output OUTPUT
                        Output file name
  -c CONFIG, --config CONFIG
                        Config file name
  --id ID               Run for just a single ID or a comma-separated list of
                        IDs
  -d, --dump-results    Dump model data for each star
  -p, --parallel        Run in parallel (uses OMP_NUM_THREADS if given,
                        otherwise 2 threads)
```

Output description:
================

See Mints & Hekker 2017 for column description. All _fit columns contain a letter designating the best-fitted function.

## List of the functions used:

* G - Gaussian (omitted in the current version, but can appear in old output file).
$f(x) = e^{-\frac{(x-p_1)^2}{2 p_2^2}}$

* T - Truncated gaussian
$$
f(x) = \left\{\begin{align}
e^{-\frac{(x-p_1)^2}{2 p_2^2}} & \textrm{if} p_3 < x < p_4; \nonumber \\
0\hskip{10pt} & otherwise \nonumber\end{align} 
\right .
$$

* L - Laplace
$$
f(x) = \left\{\begin{align}
e^{-(x - p_1) / p_2} & \textrm{if} p_3 < x < p_4; \nonumber \\
0\hskip{10pt} & otherwise \nonumber\end{align} 
\right .
$$

* S - Skew-gaussian

* F - straight line
$$
f(x) = \left\{\begin{align}
p_1 x + p_2,& \textrm{if} p_3 < x < p_4; \nonumber \\
0\hskip{10pt} & otherwise \nonumber\end{align} 
\right .
$$
* P - Student's t-distribution

Functions are selected based on symmetric KL-divirgence. *Note* that all functions are unnormalized.

When working with results, the following procedure is recommended to obtain PDF:
1. Use `get_param` function from `unidam.utils.local`. It returns a distribution class `f` and an array of parameters `p`;
2. Run `y = f(x, *p)`, where `x` are values where you want to calculate PDF.
3. The PDF for this solution is then: `y = y * uspdf_weight / y.sum()`, where `uspdf_weight` is the weight of USPDF for that solution.


Tools for single star analysis
=======================

plot_parts
----------
Allows to plot PDFs of fitted values for a given star (with id value ID). For this star, `unidam_runner.py` should be run with `-d` and `--id=ID` switches. This will produce model data in the `dump` folder. The `plot_parts.py -i ID` can be started.

Each output plot contains a histogram showing real PDF and solid lines for fits produced by UniDAM.

plot_sed
--------
Allows to plot predicted and observed SEDs for a given star (with id value ID). For this star, `unidam_runner.py` should be run with `-d` and `--id=ID` switches. This will produce model data in the `dump` folder. The `plot_sed.py -i ID` can be started.

prepare_data
------------
*Functionality of this tool can be moved to configuration file in the future*