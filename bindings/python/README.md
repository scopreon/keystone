To install Python binding from Pypi (binary), simply do:

        pip install keystone-engine


In case you want to install from source code, follow the below steps.


0. Install the core engine as dependency

   Follow README.md in the root directory to compile & install the core.


1. To install pure Python binding on *nix, run the command below in the Python bindings directory:

        $ sudo make install

  To install Python3 binding package, run the command below:
  (Note: this requires python3 installed in your machine)

        $ sudo make install3

  For example how to use Keystone API, see sample.py


2. To install Python binding on Windows:

  Run the following command in command prompt:

        C:\> C:\location_to_python\python.exe setup.py install

  Next, copy all the DLL files from the 'Core engine for Windows' package available
  on the same Keystone download page and paste it in the path:

        C:\location_to_python\Lib\site-packages\keystone\


3. Installing on macOS (including Python 3.14+):

  **Prerequisites:**
  - CMake (`brew install cmake`)
  - A working C/C++ compiler (Xcode Command Line Tools: `xcode-select --install`)

  **Option A: Install from PyPI (recommended)**

        pip install keystone-engine

  **Option B: Install from source**

  First, build and install the Keystone core engine:

        $ git clone https://github.com/keystone-engine/keystone.git
        $ cd keystone
        $ mkdir build && cd build
        $ cmake -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIBS=ON -DLLVM_TARGETS_TO_BUILD="all" -G "Unix Makefiles" ..
        $ make -j$(sysctl -n hw.logicalcpu)
        $ sudo make install

  Then install the Python binding:

        $ cd bindings/python
        $ pip install .

  Or for development mode:

        $ pip install -e .

  **Note for Apple Silicon (M1/M2/M3/M4) users:** The library is built natively
  for arm64. If you are using an x86_64 Python through Rosetta, make sure to build
  the core engine under the same architecture.

  **Note for Python 3.12+ users:** The `distutils` module was removed from the
  standard library in Python 3.12. This binding uses `setuptools` and `sysconfig`
  as replacements, so no additional steps are needed. Just make sure you have an
  up-to-date `pip` and `setuptools`:

        pip install --upgrade pip setuptools
