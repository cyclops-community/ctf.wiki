## Build Instructions for Python interface for CTF:

1. First get CTF and obtain the branch
```
git clone https://github.com/solomonik/ctf.git ctf-python
cd ctf-python
git checkout python
```
2. Configure CTF (below done with default CXXFLAGS for best performance)
```
./configure CXX=mpicxx
```
3. Build CTF shared library (below done with -j4 for four threads)
```
make ctflibso -j4
```
we now have a shared library for CTF ``lib_shared/libctf.so``.

4. Create a virtualenv and activate it.  Then install Cython and numpy in your virtualenv
```
pip3.6 install Cython
pip3.6 install numpy
```
5. If you don't already have mpi4py installed and set up, do so now
```
sudo ldconfig
sudo pip3.6 install mpi4py
```
6. Make sure you currently have no MPICH libraries installed on your system.  Then download the latest release of the MPICH library from [source](https://www.mpich.org/downloads/).  I will be using ``mpich-3.2 (stable release)`` to build the Python interface for CTF.

7. Install the MPICH library (below done with -j4 for four threads)
```
tar xzf mpich-3.2.tar.gz
cd mpich-3.2
./configure
make -j4
sudo make install
```
8. Now the tricky part, we need to configure ``setup_wrapper.py`` appropriately to build the cython front-end.  I will configure it below for my virtualenv running Python 3.6.1, with MPI built with g++ (gcc version 5.4.0).  A BLAS library needs to be installed for this step (on Ubuntu, ``sudo apt install libblas-dev``).  The default configuration currently has lines using clang++.  I use the following, which differs from the current (Jul 28, 2017) default in at least 4 ways.
```
from distutils.core import setup
from Cython.Build import cythonize
from distutils.extension import Extension
import numpy
import os

ext_module = Extension(
    "ctf",
    ["src_python/ctf.pyx"],
    language="c++",
    libraries=["ctf", "ctf_ext", "blas", "mpi"],
    extra_compile_args=["-std=c++11"],
    extra_link_args=["-std=c++11"],
    include_dirs=[numpy.get_include()],
)

setup(ext_modules = cythonize(ext_module))
```
After this is setup appropriately, we should be able to build the Python interface, producing a Python CTF library, via
```
make pylib
```
There should now be ``lib_py/ctf.so``.

9. If the Python CTF library has been built correctly, all the tests should pass when ``make test`` and ``make test2`` are run.

10. **IMPORTANT: THIS STEP DOES NOT CURRENTLY WORK (LAST TESTED ON AUG 7, 2017).**

We should now also be able to build and run some CTF python library tests 
```
make test_einsum
make test_python
make test_new
make test_base
```
and a test ```make test_live``` which launches ipython with numpy imported as np and ctf imported.
To use the Python CTF library, it should be instructive to look at how these tests work, ``Makefile:105`` shows
```LD_LIBRARY_PATH="$(LD_LIBRARY_PATH):./lib_shared" PYTHONPATH="./lib_py" python ./test/python/test_wrapper.py```
Above, we add the path to the CTF C++ shared library to the environment variable ``LD_LIBRARY_PATH`` which provides all directory lookups for shared libraries available to executables, then we append to the environment variable ``PYTHONPATH`` the path the to where the Python CTF library is. Finally, the actual python code is launched, with the environment variables telling it where to find appropriate CTF libs.