# BFM and iron-enabled BFM

BFM is a complex marine biogeochemical model that can be used through FABM.
In this workflow, FABM provides the host-model interface and MOM6 provides
physical transport, restart handling, and diagnostics for the BFM interior
state variables.

This page distinguishes a small BFM smoke test from the full iron-enabled BFM
configuration used with the OM1 MOM6--SIS2 case.

## BFM through FABM

The coupling hierarchy is:

```text
MOM6 / MOM6--SIS2
        ↓
MOM6--FABM bridge
        ↓
FABM host interface
        ↓
BFM / OGS biogeochemical model
```

MOM6 transports every BFM interior state variable as a tracer. At each
biogeochemical update, the bridge supplies physical fields to FABM, including
temperature, salinity, depth, pressure, layer thickness, radiation, and
available surface forcing. FABM then calls BFM to calculate tendencies,
diagnostics, vertical movement, and relevant fluxes.

The coupled model is technically modular:

- MOM6 does not need BFM-specific transport code;
- FABM handles the generic host-model interface;
- the selected YAML determines the BFM model structure and parameters;
- a different compatible FABM model can be used without rewriting MOM6 tracer
  transport.

## Standard BFM and iron-enabled BFM

A standard FABM installation does not necessarily include the BFM model
required by a BFM YAML. BFM must be available when FABM is configured and
compiled.

The iron-enabled BFM configuration additionally requires a BFM source revision
that defines iron-related states and processes. It must be used consistently
throughout the workflow:

```text
iron-enabled BFM source
        ↓
FABM configured against that source
        ↓
FABM installed in a dedicated prefix
        ↓
MOM6 linked against that installed FABM library
        ↓
iron-enabled BFM YAML at runtime
```

Do not use:

- an iron BFM YAML with a non-iron FABM/OGS installation;
- a YAML copied from an incompatible BFM revision;
- a MOM6 executable linked to a different FABM installation than the one
  intended for the case.

## Build the iron-enabled FABM library

The exact BFM source revision must match the selected YAML. The following
shows the general build pattern:

```bash
git clone --recurse-submodules --branch iron \
  https://github.com/inogs/bfmforfabm.git bfmforfabm-iron

cmake -S fabm -B build-fabm-bfm-iron \
  -DFABM_HOST=mom5 \
  -DFABM_REAL_KIND='selected_real_kind(13)' \
  -DCMAKE_Fortran_COMPILER=mpiifort \
  -DCMAKE_BUILD_TYPE=Release \
  -DFABM_OGS_BASE="$PWD/bfmforfabm-iron" \
  -DCMAKE_INSTALL_PREFIX="$PWD/local/fabm/mom6-bfm-iron"

cmake --build build-fabm-bfm-iron -- -j 8
cmake --install build-fabm-bfm-iron
```

`FABM_HOST=mom5` selects the generic FABM host API used by the bridge. It does
not compile or run MOM5.

Set `FABM_ROOT` to the resulting installation prefix:

```bash
export FABM_ROOT=/absolute/path/to/local/fabm/mom6-bfm-iron

test -f "$FABM_ROOT/include/fabm.mod"
find "$FABM_ROOT" -maxdepth 2 -name 'libfabm.*' -print
```

Some BFM/OGS installations also provide `libadj`. The coupled
`build_fabm_sis2.sh` wrapper detects and links this library when it is located
beside `libfabm`.

## Build MOM6 with the BFM library

Build MOM6 using the same compiler, MPI, and NetCDF environment used for the
FABM installation:

```bash
cd /absolute/path/to/MOM6-examples

export MOM6_ROOT=/absolute/path/to/MOM6
export FABM_ROOT=/absolute/path/to/local/fabm/mom6-bfm-iron
export BUILD_DIR=/scratch/$USER/mom6-build/fabm-sis2-bfm-iron
export MK_TEMPLATE=$PWD/src/mkmf/templates/<site-template>.mk
export JOBS=8

./build_fabm_sis2.sh
```

The resulting executable is:

```text
$BUILD_DIR/MOM6
```

If the linker reports unresolved MPI symbols, such as `mpi_allreduce_`, the
platform may require explicit MPI libraries after the FABM libraries, for
example:

```text
-lmpifort -lmpi
```

This is a compiler/linker configuration issue. Rebuild after correcting the
wrapper and retain the same module environment in the run script.

## BFM smoke test versus full BFM test

The repository includes two conceptually different BFM YAML configurations:

| Configuration | Purpose |
|---|---|
| `tools/fabm/configurations/fabm_bfm_smoke.yaml` | Minimal technical test that verifies a BFM-capable library can initialize and exchange state with MOM6. It is not a complete BFM simulation. |
| `tools/fabm/configurations/fabm_bfm_iron_9pft.yaml` | Reference full iron-enabled BFM configuration for the tested OM1 workflow. It declares many interior state variables and is computationally expensive. |

Use the smoke configuration first on any new machine. Only proceed to the
full configuration after the build, external data links, layouts, runtime
modules, and small test output have been verified.

## Runtime configuration

Enable BFM through the FABM bridge in `MOM_override`:

```text
USE_FABM_TRACERS = True
FABM_CONFIG_FILE = "fabm.yaml"
```

For the full iron-BFM workflow, the following tested bridge settings are
typically required:

```text
MAX_FIELDS = 128

FABM_LIGHT_ATTENUATION = 0.04
FABM_WIND_SPEED = 0.0
FABM_SURFACE_AIR_PRESSURE = 101325.0
FABM_ATMOSPHERIC_CO2 = 420.0
FABM_ICE_AREA_FRACTION = 0.0

FABM_CONTRACTED_LAYER_BUG = False
FABM_MINIMUM_ACTIVE_THICKNESS = 0.1
FABM_MAXIMUM_VERTICAL_SUBSTEPS = 100
```

The fallback values are used only when MOM6 does not provide the corresponding
field. In a coupled MOM6--SIS2 case, available MOM6 shortwave radiation and
SIS2 ice-area fraction are passed to FABM for the BFM light calculation.

`MAX_FIELDS` is a MOM6 tracer/restart-field registration limit. It is not the
same as `MAX_INPUT_FIELDS`. Full BFM may fail during initialization if this
limit is too small.

## Initial conditions

A BFM smoke test can use YAML default values. A scientifically motivated full
BFM cold start normally needs a complete NetCDF initial-condition file:

```text
FABM_INITIAL_CONDITIONS_FILE = "INPUT/fabm_bfm_initial_conditions.nc"
FABM_INITIAL_CONDITIONS_ON_GRID = True
```

The file must contain every active BFM interior state. Observations often
provide only a subset, such as nitrate, phosphate, silicate, dissolved iron,
oxygen, carbon variables, phytoplankton, and zooplankton.

The `prepare_bfm_iron_ic.py` tool combines mapped observed fields with YAML
defaults for states without observed initial values. This creates a complete
file that can be read by MOM6.

For the tested Copernicus iron workflow:

```text
source dissolved iron: mmol m-3
BFM iron state:        umol m-3
conversion factor:     1000
```

Always check the source-data and YAML units before applying this conversion.

## Diagnostics

Only variables named in `diag_table` are written. Do not begin by outputting
every BFM state at high temporal frequency because the resulting NetCDF files
can be very large.

Useful initial diagnostics include:

- nitrate (`N3_n`);
- phosphate (`N1_p`);
- silicate (`N5_s`);
- dissolved iron (`N7_f`);
- oxygen and selected carbon pools;
- total chlorophyll (`fabm_total_chlorophyll`);
- selected source tendencies;
- PAR or other light diagnostics where configured.

Use `tools/fabm/templates/diag_table.bfm` as a starting fragment and ensure
diagnostic names exactly match the selected YAML.

## Performance considerations

Full BFM is substantially more expensive than a compact NPZD model because it
evaluates many state variables, interactions, diagnostics, and—in some
configurations—fast sinking processes.

For large coupled runs:

- test the configuration first for a few days;
- use a valid MPI layout for the requested rank count;
- place outputs and restarts on scratch;
- avoid unnecessary high-frequency diagnostics;
- increase `domains_stack_size` if MOM6 reports an FMS stack overflow;
- check vertical-movement CFL limits before increasing timestep or sinking
  speed;
- compare performance using repeated runs and retain only compact timing
  records during scaling benchmarks.

## Current limitations

The BFM implementation uses the generic MOM6--FABM interior-state bridge.
It does not yet support BFM state variables attached directly to the sea
surface or bottom.

A successful BFM integration demonstrates that the software coupling and
selected numerical configuration work. It does not replace validation against
observations, parameter calibration, mass-balance assessment, or assessment
of forcing and initial-condition uncertainty.

## Related pages

- [Installation and builds](Installation-and-builds)
- [OM1 external input data](OM1-external-input-data)
- [YAML, NetCDF initial conditions, and restarts](YAML-NetCDF-initial-conditions-and-restarts)
- [Copernicus preprocessing](Copernicus-preprocessing)
- [Troubleshooting](Troubleshooting)
- [Full reproducibility tutorial](https://github.com/MinahilAB/MOM6-examples/blob/fabm-port-examples/docs/FABM_BFM_TUTORIAL.md)