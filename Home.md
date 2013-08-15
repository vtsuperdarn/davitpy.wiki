## Welcome to the DaViT-py wiki!
***

### Contents
* [Install](./wiki#install)
* [Dependencies](./wiki#dependencies)
* [Modules](./wiki#modules)
* [Useful tutorials](./wiki#useful-tutorials)
* [For Windows users](./wiki#for-windows-users)
* [Other related python project(s)](./wiki#other-related-python-projects)

***

HELP US find a new definitive name for DaViTpy that will speak to the space science community:
https://docs.google.com/forms/d/1f54Tx_KPDBe-Fp5tA6duiXqXjOPLV4M1d57tCnToTas/viewform


### Install

Install instructions are provided in the accompanying [README.md](https://github.com/vtsuperdarn/davitpy/blob/master/README.md). Since we are still developing some fundamental aspects of this toolkit, the install process can still be a bit bumpy, but it will eventually become easier.

If you have any questions, or encounter any bug, please contact us either through the [issues reporting page](https://github.com/vtsuperdarn/davitpy/issues) or our [Google User Group](https://groups.google.com/forum/?fromgroups&hl=en#!forum/davitpy-users).


### Dependencies

We tried to keep that list short... and failed. But be assured, all of these modules are there for a very good reason, and to serve the greater purpose of making space science a little bit easier (in spite of the slightly increased complexity of installing our toolkit):

* [RST](https://github.com/vtsuperdarn/RSTLite) (for now)
* [IPython](http://ipython.org/)
* [NumPy](http://numpy.scipy.org/)
* [SciPy](http://www.scipy.org/)
* [Matplotlib](http://matplotlib.sourceforge.net/)
* [basemap](http://matplotlib.github.com/basemap/))
* [h5py](http://code.google.com/p/h5py/)
* [pyMongo](http://api.mongodb.org/python/current/)
* [PIL](http://www.pythonware.com/products/pil/)
* [MPI](http://www.mpich.org/)
* [Fortran](http://gcc.gnu.org/wiki/GFortran)

Whenever possible, we have designed install scripts for various systems, which should help you install most of these dependencies. However, you may have to get your hands dirty and install some of these yourself. 

### Modules

* GME: GeoMagnetic Environment, includes data from multiple sources (Kp, AE/AU/AL, A/SYMH, Dst, POES...)
* PyDARN: SuperDARN data access and plotting
* Models: multiple space science models (IRI, IGRF, MSIS, Tsyganenko, AACGM) and ray-tracing
* Utils: general useful tools

### Useful tutorials

#### Python

* A short introduction to python and other helpful hints for the VT SuperDARN group ([Git Repository](https://github.com/vtsuperdarn/python_tutorial), [Wiki](https://github.com/vtsuperdarn/python_tutorial/wiki)): This includes install instruction for Python on various platform, IPython notebooks full of examples and instructions on how to set-up an IPython notebook server. 

* [Codecademy](http://www.codecademy.com/tracks/python) Basic training in Python

* [Udacity - CS101](https://www.udacity.com/course/cs101)

* [Python Boot Camp](https://sites.google.com/site/pythonbootcamp/lectures)

* [Python tips, tricks and hacks](http://www.siafoo.net/article/52)

* [Python speed](http://wiki.python.org/moin/PythonSpeed/)

#### Python modules

* [SciPy lecture notes](http://scipy-lectures.github.com/)

* [A quick video tutorial about h5py](http://www.youtube.com/watch?v=dEtC6bRcjvc)

* [A video overview of SpacePy](http://archive.org/details/Scipy2010-StevenK.Morley-Spacepy-APython-basedLibraryOfToolsFor)

#### Git/Github
    
* [Git cheatsheet](http://ndpsoftware.com/git-cheatsheet.html)


### For Windows users

* [Python Extension Packages for Windows](http://www.lfd.uci.edu/~gohlke/pythonlibs/): provides unofficial 32- and 64-bit Windows binaries for many scientific open-source extension packages such as NumPy, SciPy, and Matplotlib.

* [Getting IPython Notebook running on Windows 7](http://jaket.is-a-geek.com/blog/computer/getting-ipython-notebook-running-on-windows-7): Once you've installed IPython, open a Windows command prompt and change to the C:\Python27\Scripts directory.  Using easy_install (see link), install the pandas and tornado packages.  You will then be able to run Notebook using the Windows command prompt from within the Python27\Scripts directory (but NOT an IPython terminal).


### Other related python project(s)

* [SpacePy](http://spacepy.lanl.gov/) (LANL)

* [AstroPy](http://www.astropy.org/)