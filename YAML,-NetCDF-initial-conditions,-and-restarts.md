# YAML, NetCDF initial conditions, and restarts

This page explains how the MOM6--FABM bridge initializes biogeochemical state
variables and how that state is continued through restarts.

The bridge supports FABM **interior state variables**. MOM6 registers these as
tracers, transports them, includes them in restart files, and writes them
through its diagnostic system.

## Initialization precedence

For each FABM interior tracer, MOM6 uses the following precedence:

```text
MOM6 restart state
        ↓
NetCDF FABM initial-condition file
        ↓
YAML initialization value
```

In other words:

1. A restart has highest priority.
2. A NetCDF initial-condition file is used only for a cold start without a
   usable restart.
3. YAML `initialization` values are used when no restart and no NetCDF FABM IC
   file are configured.

## Enable FABM at runtime

Compile-time support is enabled when MOM6 is built with the FABM bridge. A
particular case enables it in `MOM_override`:

```text
USE_FABM_TRACERS = True
FABM_CONFIG_FILE = "fabm.yaml"
```

The selected YAML file must be visible to every MPI rank. It declares the
FABM model, its active state variables, parameter values, couplings, and
default initialization values.

Copy a YAML into the run directory as `fabm.yaml`, or provide a valid relative
or absolute path in `FABM_CONFIG_FILE`.

## YAML-only cold starts

A YAML-only cold start is appropriate for a technical smoke test, idealized
experiment, or configuration where uniform initial values are scientifically
justified.

For example, the supplied NPZD configuration declares four state variables:

```text
npzd_nut
npzd_phy
npzd_zoo
npzd_det
```

Their initial values are set in:

```text
tools/fabm/configurations/fabm_npzd.yaml
```

A BFM smoke YAML can also initialize a small technical test. However, a full
BFM configuration normally has many active state variables and may need
spatially varying initial fields for a realistic application.

## NetCDF FABM initial conditions

To initialize active FABM tracers from a NetCDF file already on the MOM6
tracer grid, add the following to the active `MOM_override`:

```text
FABM_INITIAL_CONDITIONS_FILE = "INPUT/fabm_initial_conditions.nc"
FABM_INITIAL_CONDITIONS_ON_GRID = True
```

The NetCDF file must satisfy all of the following requirements:

- contain every active FABM **interior** state variable;
- use variable names expected by the selected YAML;
- use compatible units;
- use horizontal and vertical coordinates compatible with the MOM6 tracer grid;
- provide a suitable initial time record;
- be available to every MPI rank through the case `INPUT/` directory.

For example, an NPZD NetCDF file must contain all four active NPZD variables.
A full BFM NetCDF file must contain all active BFM state variables—not only
the observed subset such as nitrate, phosphate, iron, phytoplankton, or
zooplankton.

## Preparing initial conditions from observations

The bridge does not directly ingest an arbitrary observational product.
External data must first be made compatible with the MOM6 grid and the chosen
FABM/BFM configuration.

The generic workflow is:

```text
source biogeochemical NetCDF fields
        ↓
horizontal and vertical interpolation to MOM6 tracer points
        ↓
MOM6-grid biogeochemical fields
        ↓
mapping to FABM/BFM state-variable names
        ↓
complete FABM/BFM initial-condition NetCDF file
```

The reusable tools are located in:

```text
tools/fabm/scripts/
```

| Script | Purpose |
|---|---|
| `regrid_bgc_to_mom6.py` | Interpolates source biogeochemical fields horizontally and vertically to the MOM6 tracer grid. |
| `map_bgc_to_fabm_ic.py` | Maps regridded source variables to simple FABM state names, such as NPZD variables. |
| `prepare_bfm_iron_ic.py` | Creates a complete iron-BFM IC file using mapped observed fields where available and YAML defaults for remaining BFM states. |

Inspect each interface before running it:

```bash
python3 tools/fabm/scripts/regrid_bgc_to_mom6.py --help
python3 tools/fabm/scripts/map_bgc_to_fabm_ic.py --help
python3 tools/fabm/scripts/prepare_bfm_iron_ic.py --help
```

Keep the raw source files, licence information, grid and mask files, mapping
JSON, commands, source revisions, and generated NetCDF file with each
experiment.

## Copernicus example

The Copernicus workflow provides an example of spatially varying initial
conditions. Source nutrient, plankton, oxygen, carbon, and iron fields are
regridded to the MOM6 OM1 tracer grid and mapped to selected BFM state
variables.

Unobserved BFM state variables still need valid values. The iron-BFM
preparation workflow fills these remaining fields using their YAML defaults,
producing a complete NetCDF file that MOM6 can initialize.

Check units explicitly. In the tested workflow:

```text
Copernicus dissolved iron: mmol m-3
BFM iron state:            umol m-3
conversion:                multiply by 1000
```

This conversion is product- and configuration-specific; do not apply it
without checking the units of a new source dataset and YAML configuration.

## Restart-based continuation

MOM6 restart files contain the evolving physical ocean, sea ice, and FABM
interior tracer state. Once a run writes a restart, do not use the YAML or
initial-condition file to continue it.

For an initial segment:

```text
input_filename = 'n'
restart_input_dir = 'INPUT'
restart_output_dir = 'RESTART'
```

For a continuation segment:

```text
input_filename = 'r'
restart_input_dir = 'RESTART'
restart_output_dir = 'RESTART'
```

The exact namelist location can differ between MOM6 cases. Avoid defining the
same option inconsistently in both `input.nml` and `MOM_override`.

A restart continuation uses the most recent state from the restart directory.
It does not reinitialize FABM tracers from YAML or from
`FABM_INITIAL_CONDITIONS_FILE`.

## Multi-year repeated-forcing experiments

For a repeated-forcing experiment:

1. Run year one as a new run (`input_filename = 'n'`).
2. Save the final MOM6/SIS2/FABM restart files.
3. Start the next segment as a restart (`input_filename = 'r'`).
4. Continue writing updated restarts after each segment.

This produces continuous ocean, sea-ice, and biogeochemical evolution across
years.

Atmospheric forcing is different: JRA forcing files remain external input
files. If the same padded annual forcing is used repeatedly, the atmosphere
repeats each year. Such an experiment is useful for technical and sensitivity
studies, but it is not a historical multi-year atmospheric simulation.

## Related pages

- [Installation and builds](Installation-and-builds)
- [OM1 external input data](OM1-external-input-data)
- [BFM and iron-enabled BFM](BFM-and-iron-enabled-BFM)
- [Copernicus preprocessing](Copernicus-preprocessing)
- [Full reproducibility tutorial](https://github.com/MinahilAB/MOM6-examples/blob/fabm-port-examples/docs/FABM_BFM_TUTORIAL.md)