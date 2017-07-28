## Build instructions for Python interface for CTF:

1. First get CTF and obtain the branch
```
git clone git@github.com:solomonik/ctf ctf-python
cd ctf-python
git checkout python
```
2. Configure CTF (below done without optimizations to lower build-time, leave default CXXFLAGS for best performance)
```
./configure CXX=mpicxx CXXFLAGS="-g -O0"
```
3. Build CTF shared library (-j2 with two threads, for lower build time)
```
make ctflibso -j4
```
we now have a shared library for CTF ``lib_shared/libctf.so``.
4. Now the tricky part, we need to configure ``setup_wrapper.py`` appropriately to build the cython front-end. I will configure it below for my virtualenv running Python 3.4.3, with MPI built with g++ (version 4.8.4). A BLAS libraries need to be installed for this step (on Ubuntu, ``apt install libblas-dev``). The default configuration currently has lines using clang++. I use the following, which differs from the current (Jul 28, 2017) default in at least 3 ways.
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
    libraries=["ctf", "ctf_ext", "blas", "mpicxx"],
    extra_compile_args=["-std=c++11"],
    extra_link_args=["-std=c++11"],
    include_dirs=[numpy.get_include()],
)

setup(ext_modules = cythonize(ext_module))
```
After this is setup appropriately, we should be able to build the python interface, producing a python CTF library, via
```
make pylib
```
There should now be ``lib_py/ctf.so``.

5. We should now also be able to build and run some CTF python library tests 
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


