## Welcome to the DaViT-py wiki!

HELP US find a new definitive name for DaViTpy that will speak to the space science community:
https://docs.google.com/forms/d/1f54Tx_KPDBe-Fp5tA6duiXqXjOPLV4M1d57tCnToTas/viewform

### Install

A simple install script for Ubuntu and MacOS is provided to install all the required packages. Then just clone this repository wherever you want it, edit your environment variables and start contributing!

### Required modules

* [IPython](http://ipython.org/): this is an interactive interface making visualization and other simple operations much easier. I recommend watching the following [video](http://ipython.org/videos.html) to get to know this fundamental layer to python (also helps getting to know python syntax and simple commands)

* [NumPy](http://numpy.scipy.org/): provides most of the data manipulation functions, including arrays, data files I/O... 

* [SciPy](http://www.scipy.org/): provides more advanced data analysis functions, such as fitting routines, fft...

* [Matplotlib](http://matplotlib.sourceforge.net/): plotting library designed to reproduce matlab-like plots (includes mapping tools, see [basemap](http://matplotlib.github.com/basemap/))

* [h5py](http://code.google.com/p/h5py/): HDF5 file I/O

* [pyMongo](http://api.mongodb.org/python/current/): python interface to MongoDB

### Other python project(s) we may want to look into...

* [SpacePy](http://spacepy.lanl.gov/) (LANL)

* [AstroPy](http://www.astropy.org/)

### Useful tutorials

* A short introduction to python and other helpful hints for the VT SuperDARN group ([Git Repository](https://github.com/vtsuperdarn/python_tutorial), [Wiki](https://github.com/vtsuperdarn/python_tutorial/wiki)): This includes install instruction for Python on various platform, IPython notebooks full of examples and instructions on how to set-up an IPython notebook server. 

* [Codecademy](http://www.codecademy.com/tracks/python) Basic training in Python
    
* [Git cheatsheet](http://ndpsoftware.com/git-cheatsheet.html)

* [Python Boot Camp](https://sites.google.com/site/pythonbootcamp/lectures)

* [Python tips, tricks and hacks](http://www.siafoo.net/article/52)

* [SciPy lecture notes](http://scipy-lectures.github.com/)

* [A quick video tutorial about h5py](http://www.youtube.com/watch?v=dEtC6bRcjvc)

* [A video overview of SpacePy](http://archive.org/details/Scipy2010-StevenK.Morley-Spacepy-APython-basedLibraryOfToolsFor)

* [Python speed](http://wiki.python.org/moin/PythonSpeed/)

### For Windows users

* [Python Extension Packages for Windows](http://www.lfd.uci.edu/~gohlke/pythonlibs/): provides unofficial 32- and 64-bit Windows binaries for many scientific open-source extension packages such as NumPy, SciPy, and Matplotlib.

* [Getting IPython Notebook running on Windows 7](http://jaket.is-a-geek.com/blog/computer/getting-ipython-notebook-running-on-windows-7): Once you've installed IPython, open a Windows command prompt and change to the C:\Python27\Scripts directory.  Using easy_install (see link), install the pandas and tornado packages.  You will then be able to run Notebook using the Windows command prompt from within the Python27\Scripts directory (but NOT an IPython terminal).