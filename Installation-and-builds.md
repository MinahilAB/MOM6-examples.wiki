# Installation and builds

This page summarizes how to obtain compatible source trees and build MOM6 with
FABM, optional SIS2 sea ice, and optional BFM. The maintained detailed
commands are in the
[reproducibility tutorial](https://github.com/MinahilAB/MOM6-examples/blob/fabm-port-examples/docs/FABM_BFM_TUTORIAL.md).

## Required repositories

For coupled MOM6--SIS2--FABM, clone:

```bash
git clone --recursive --branch fabm-port \
  git@github.com:MinahilAB/MOM6.git MOM6

git clone --recursive --branch fabm-port-examples \
  git@github.com:MinahilAB/MOM6-examples.git MOM6-examples

git clone --recursive https://github.com/fabm-model/fabm.git fabm
```

For BFM, also obtain a compatible BFM/OGS source tree. For iron-enabled BFM,
use the BFM iron branch compatible with the supplied iron-BFM YAML.

## Compatibility requirements

FABM and MOM6 must be compiled using the same:

- Fortran compiler;
- MPI implementation;
- NetCDF-C and NetCDF-Fortran installation;
- floating-point precision convention.

Before compiling, record the software environment:

```bash
module list
which mpiifort
nc-config --all
nf-config --all
```

## Build FABM

`FABM_ROOT` must be the FABM installation prefix, not the FABM source or CMake
build directory. It must contain `include/fabm.mod` and `lib/` or `lib64/`.

```bash
export FABM_SOURCE=/absolute/path/to/fabm
export FABM_ROOT=/absolute/path/to/local/fabm/mom6-bfm-iron
```

Build a separate FABM installation for each configuration, for example:

- standard FABM/NPZD;
- BFM;
- iron-enabled BFM.

Do not overwrite one installed FABM library with another.

A standard FABM build has this general pattern:

```bash
cmake -S "$FABM_SOURCE" -B build-fabm-mom6 \
  -DFABM_HOST=mom5 \
  -DFABM_REAL_KIND='selected_real_kind(13)' \
  -DCMAKE_Fortran_COMPILER=mpiifort \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX="$FABM_ROOT"

cmake --build build-fabm-mom6 --parallel 8
cmake --install build-fabm-mom6
```

`FABM_HOST=mom5` selects the generic FABM host interface used by this bridge;
it does not build or run MOM5.

For BFM or iron-enabled BFM, configure FABM against the corresponding
BFM/OGS source and install it in a distinct prefix. Consult the
[compatibility guide](https://github.com/MinahilAB/MOM6-examples/blob/fabm-port-examples/FABM_PORT.md)
for the iron-BFM build example.

## Build coupled MOM6--SIS2--FABM

The `MOM6-examples` repository provides `build_fabm_sis2.sh`.

```bash
cd /absolute/path/to/MOM6-examples

export MOM6_ROOT=/absolute/path/to/MOM6
export FABM_ROOT=/absolute/path/to/local/fabm/mom6-bfm-iron
export BUILD_DIR=/scratch/$USER/mom6-build/fabm-sis2-bfm-iron
export MK_TEMPLATE=$PWD/src/mkmf/templates/<site-appropriate-template>.mk
export JOBS=8

./build_fabm_sis2.sh
```

The coupled executable is created at:

```text
$BUILD_DIR/MOM6
```

Use an external build directory, preferably on scratch. Do not commit build
directories or executable files.

Some systems require explicit MPI libraries at link time, for example
`-lmpifort -lmpi`, after the FABM libraries. This is platform-specific; use
the same compiler/MPI/NetCDF environment for both FABM and MOM6.

## Select the executable for a case

```bash
cd /path/to/MOM6-examples/ice_ocean_SIS2/OM_1deg_fabm
ln -sfn "$BUILD_DIR/MOM6" MOM6
test -x ./MOM6
```

Rebuild MOM6 after changing MOM6 bridge source, SIS2 source, compiler/MPI
libraries, or the FABM installation. Changing a YAML file, namelist,
diagnostic table, or NetCDF initial-condition file does not require a rebuild.

## Further guidance

- [MOM6 bridge documentation](https://github.com/MinahilAB/MOM6/blob/fabm-port/docs/FABM.md)
- [Coupled build and compatibility guide](https://github.com/MinahilAB/MOM6-examples/blob/fabm-port-examples/FABM_PORT.md)
- [Full reproducibility tutorial](https://github.com/MinahilAB/MOM6-examples/blob/fabm-port-examples/docs/FABM_BFM_TUTORIAL.md)
- [Templates, sample YAML files, and initial-condition tools](https://github.com/MinahilAB/MOM6-examples/tree/fabm-port-examples/tools/fabm)