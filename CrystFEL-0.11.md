# CrystFEL 0.11

This is not part of the tutorial; this is my notes on installation and results of initial evaluation.

## Installation

SACLA HPC does not have direct internet access. Thus, compilation with Meson is tricky.

### Meson

```sh
wget https://github.com/mesonbuild/meson/releases/download/1.4.0/meson-1.4.0.tar.gz
wget https://www.desy.de/~twhite/crystfel/crystfel-0.11.0.tar.gz
# then rsync to the HPC

tar xzvf meson-1.4.0.tar.gz 
ninja-linux.zip 
mv ninja ~/local/bin/
```

### HDF5 libraries

With CMake, specifying HDF5 libraries is easy; just set the `HDF5_ROOT` variable. It is harder with Meson.

Older Meson could find HDF5 by `h5cc` but this feature was
[deleted in 2020](https://github.com/mesonbuild/meson/commit/b7cb30e175f28b6af555a04bcf7e000eb330578e) (why?).
Meson needs `pkg-config`'s `*.pc` files.
These are created only when the HDF5 library is built with CMake, not by Autotools.
This missing feature is [one of the earliest issues](https://github.com/HDFGroup/hdf5/issues/8) (#8 out of > 4400) in their GitHub, but has not been addressed. In summary, we have to build HDF5lib with CMake.

TO BE WRITTEN... (HPC went into maintenance when I started writing this!)