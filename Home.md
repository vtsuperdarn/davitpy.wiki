## Welcome to the DaViT-py wiki!
***

### Contents
* [Install](./wiki#install)
* [Dependencies](./wiki#dependencies)
* [Modules](./wiki#modules)
* [Useful tutorials](./wiki/Tutorials)
* [IPython notebooks](./wiki/IPython-Notebooks)
* [For Windows users](./wiki/Windows)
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


### Other related python project(s)

* [SpacePy](http://spacepy.lanl.gov/) (LANL)

* [AstroPy](http://www.astropy.org/)