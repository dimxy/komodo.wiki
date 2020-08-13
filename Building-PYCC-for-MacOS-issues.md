# Several issues when building PYCC komodod and pycctx.so lib for MacOS

Used MacOS: Catalyna

### Building komodod with Python Engine on MacOS

Note: To build komodod with pycc support you also need to pass --enable-pycc flag to configure.

Where the reference to the python lib is. 
The ref to Python lib is defined in src/Makefile.am.
Be careful it defines both version numbers (3.n), you should install the exact version as default. It was initially set by -lpython3.6m
but I changed it to 3.7 as 3.6 installation is not directly supported on my MacOS.

To make headers like "Python.h" available for the compiler I added<br>
`-L /Library/Developer/CommandLineTools/Library/Frameworks/Python3.framework/Versions/3.7/headers` to CPPFLAGS var in build-mac.sh

When komodod was built it could not load with an error 'Python3 could not be found'. The `otool -L komodod` showed that a dylib relative dependency to the python3 was added: `@rpath/Python3.framework/Versions/3.7/Python3`. To resolve it I added `-Wl,-rpath,/Library/Developer/CommandLineTools/Library/Frameworks` param to CXXFLAGS var in build-mac.sh

### Building libpycctx.dylib on MacOS
When I built libpycctx.dylib (running make) make ended with a lot of errors like: 
```
Undefined symbols for architecture x86_64:
            "_PyImport_ExecCodeModuleEx", referenced from:
                pyo3::types::module::PyModule::from_code::h5221d5256e3ab9a9 in libpyo3-a79a90d0681fac3f.rlib(pyo3-a79a90d0681fac3f.pyo3.dl3qelwn-cgu.9.rcgu.o)
```
The solution to fix those build errors for Mac was found here: https://github.com/PyO3/pyo3, it is to create a ~/.cargo/config with params (or add to an existing config):
```
[target.x86_64-apple-darwin]
rustflags = [
  "-C", "link-arg=-undefined",
  "-C", "link-arg=dynamic_lookup",
]
```

When libpycc.dylib is built successfully it is needed to make a link to it from the ./pycc directory
```
pycc % ln -s ./target/release/libpycctx.dylib pycctx.so
```
(note .so extension)

