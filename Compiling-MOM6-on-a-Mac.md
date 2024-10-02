This information is derived from compiling the model on a 2018 MacBook Pro, running OSX 13.2 (Ventura).

# `autoconf` approach
Detailed instructions [here](https://github.com/NOAA-GFDL/MOM6/tree/dev/gfdl/ac).

*Preliminary steps*:
1. Deactive any `conda` environment. Details of setting up an appropriate `conda` environment can be found [here](https://github.com/NOAA-GFDL/MOM6-examples/wiki/Compiling-on-MacBook-M1-chip-using-conda-environment). For this set-up, I am installing everything in the native user environment (i.e. not `conda`). **Note that you need to deactivate `conda` each time before you create the Makefile using `autoconf`, otherwise it will pick up some of the associated `conda` packages and lead to errors**.
2. Set up environment, using `homebrew` to install required dependencies (see dependencies [here](https://github.com/NOAA-GFDL/MOM6-examples/wiki/MacOS-Compiler-Environment#dependencies)):
```
brew install make
brew install gfortran
brew install mpich
brew install netcdf
brew install netcdf-fortran
brew install autoconf
brew install automake
```
(Ensure that command line tools (`xcode`) are up-to-date. I ran `sudo xcode-select --install` to ensure this was the case.)

*Compile steps*
1. Compile FMS
    1. Issue `make -j` in `src/MOM6/ac/deps`. This clones and compiles `FMS` and builds it in the local directory.
2. Create configuration script
    1. Issue `autoreconf` in `src/MOM6/ac`. Creates `configure` script in local directory.
3. Compile the model
    1. Create `build` directory (preferable to do this in `MOM6-examples/build`).
    2. Execute `configure` script (found in `src/MOM6/src/ac`) to create a `Makefile`.
    3. Issue `make -j` in `build` directory to compile.