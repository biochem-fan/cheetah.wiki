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

With CMake, specifying which HDF5 libraries to use is easy; just set the `HDF5_ROOT` variable.
It is harder with Meson.

Older Meson could find HDF5 by `h5cc` but this feature was
[deleted in 2020](https://github.com/mesonbuild/meson/commit/b7cb30e175f28b6af555a04bcf7e000eb330578e) (why?).
Meson needs `pkg-config`'s `*.pc` files.
These are created only when the HDF5 library is built with CMake, but not with Autotools.
This missing feature is [one of the earliest issues](https://github.com/HDFGroup/hdf5/issues/8) (#8 out of > 4400) in their GitHub, but has not been addressed. In summary, we have to build HDF5lib with CMake.

Building HDF5 with CMake is very tricky!
Carefully follow guidances in [release_docs/INSTALL_CMake.txt](https://github.com/HDFGroup/hdf5/blob/develop/release_docs/INSTALL_CMake.txt).

```sh
wget https://github.com/HDFGroup/hdf5/archive/refs/tags/hdf5_1.14.4.2.tar.gz
# rsync to the HPC
wget https://github.com/HDFGroup/hdf5_plugins/archive/refs/tags/hdf5-1.14.4.tar.gz
# rsync to the HPC and RENAME this to hdf5_plugins.tar.gz
# Why do they name this as "hdf5" not "hdf5_plugins"? Very confusing.
wget https://github.com/madler/zlib/releases/download/v1.3.1/zlib-1.3.1.tar.gz
# rsync to the HPC and RENAME this to zlib-1.3.tar.gz

mkdir hdf5-1.14.4.2-build
cd hdf5-1.14.4.2-build
# put hdf5_plugins.tar.gz and zlib-1.3.tar.gz here
tar xzvf hdf5_1.14.4.2.tar.gz
# The directory name must be EXACTLY like this!
# I would say this is a packaging error.
mv hdf5-hdf5_1.14.4.2 hdf5-1.14.4-2

cp hdf5-1.14.4-2/config/cmake/scripts/CTestScript.cmake .
cp hdf5-1.14.4-2/config/cmake/scripts/HDF5config.cmake .
cp hdf5-1.14.4-2/config/cmake/scripts/HDF5options.cmake .

module load  cmake/3.20.3_gcc-4.8.5
INSTALLDIR=/home/sacla_sfx_app/local ctest -S HDF5config.cmake,BUILD_GENERATOR=Unix -C Release -VV -O hdf5.log

cd ~/local
bash ../packages/hdf5-1.14.4.2-build/build/HDF5-1.14.4.2-Linux.sh
# say No to "Do you want to include the subdirectory HDF5-1.14.4.2-Linux?"
```

After all this hussle, the `pkg-config` files are broken!
We have to fix the path.

```
cd /home/sacla_sfx_app/local/HDF_Group/HDF5/1.14.4.2/lib/pkgconfig
sed -i.bak -e s,packages/hdf5-1.14.4.2-build,local,g *.pc

# This replaces the wrong prefix
# prefix=/home/sacla_sfx_app/packages/hdf5-1.14.4.2-build/HDF_Group/HDF5/1.14.4
# into
# prefix=/home/sacla_sfx_app/local/HDF_Group/HDF5/1.14.4
```