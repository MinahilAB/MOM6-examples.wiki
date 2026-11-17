# OM1 external input data

The `ice_ocean_SIS2/OM_1deg` and `OM_1deg_fabm` configurations do not include
their large NetCDF input files in Git. The case `INPUT/` directory consists
primarily of symbolic links into a shared dataset tree.

This page explains the required data layout for the OM1 MOM6--SIS2--FABM/BFM
examples.

## Required archives

Obtain the following MOM6-examples input-data archives:

```text
OM_1deg.tgz
obs.woa13.tgz
reanalysis-sample.tgz
```

They provide:

| Archive | Main contents | Purpose |
|---|---|---|
| `OM_1deg.tgz` | Grid, topography, masks, mosaics, vertical-grid files | OM1 ocean and sea-ice geometry |
| `obs.woa13.tgz` | WOA13 potential temperature and salinity climatology | Physical ocean initial conditions |
| `reanalysis-sample.tgz` | Short JRA55-do atmospheric forcing sample | Short smoke tests |

For a one-year or repeated-forcing multi-year test, also obtain:

```text
reanalysis.tgz
```

This archive provides the annual/padded JRA55-do forcing files. The short
sample covers only a few days and cannot drive a one-year simulation.

Follow the upstream MOM6-examples data-download instructions or obtain these
archives from the local data service available on your HPC system. Preserve
the licence and provenance of all external datasets.

## Dataset directory layout

Extract the archives into one shared directory. A typical resulting layout is:

```text
datasets/
  OM_1deg/
    INPUT/
      grid_spec.nc
      ocean_hgrid.nc
      ocean_mask.nc
      topog.nc
      ...
  obs/
    NOAA-NODC/
      WOA13/
        v2a/
          woa13_decav_ptemp_monthly_fulldepth_01.nc
          woa13_decav_s_monthly_fulldepth_01.nc
  reanalysis/
    JRA55-do/
      v1.4.0/
        short_sample/
          rsds_JRA_sample.nc
          rlds_JRA_sample.nc
          ...
        padded/
          rsds_input4MIPs_...padded.nc
          rlds_input4MIPs_...padded.nc
          ...
```

The exact file names can differ slightly between archive versions. The
important requirement is that the symbolic links in the OM1 `INPUT/`
directory resolve to real files in the shared dataset tree.

## Connect the datasets to MOM6-examples

At the root of the `MOM6-examples` checkout, create a `.datasets` link:

```bash
cd /absolute/path/to/MOM6-examples

ln -sfn /absolute/path/to/datasets .datasets
```

The upstream OM1 case and the FABM overlay use links relative to this
repository-level `.datasets` directory.

Verify important links:

```bash
readlink -e ice_ocean_SIS2/OM_1deg/INPUT/grid_spec.nc
readlink -e ice_ocean_SIS2/OM_1deg/INPUT/ocean_hgrid.nc
readlink -e ice_ocean_SIS2/OM_1deg/INPUT/JRA_rsds.nc
readlink -e ice_ocean_SIS2/OM_1deg/INPUT/woa13_decav_ptemp_monthly_fulldepth_01.nc
```

Each command must print an existing file path.

A list of symbolic links is normal:

```bash
find -L ice_ocean_SIS2/OM_1deg/INPUT -xtype l -print
```

Use `readlink -e` or `ls -lL` to determine whether a link actually resolves.

## WOA13 physical initial conditions

Some older OM1 settings refer to an obsolete combined WOA05 file:

```text
WOA05_pottemp_salt.nc
```

with variables:

```text
PTEMP
SALT
```

The WOA13 archive used in this workflow instead provides separate files:

| WOA13 file | Variable | Use |
|---|---|---|
| `woa13_decav_ptemp_monthly_fulldepth_01.nc` | `ptemp_an` | Initial potential temperature |
| `woa13_decav_s_monthly_fulldepth_01.nc` | `s_an` | Initial salinity |

When using WOA13, apply the settings in:

```text
tools/fabm/templates/MOM_input.woa13_z_initialization
```

to the active case `MOM_input`. Do not mix WOA05 file names with WOA13
variable names.

## Atmospheric forcing duration

The short JRA55-do sample is appropriate for a one-day or three-day smoke
test. A longer run fails when its model time exceeds the available forcing
time range.

Use the padded annual JRA55-do files for a one-year integration. For a
multi-year repeated-forcing experiment, the same annual atmospheric forcing
may be used repeatedly while MOM6, SIS2, and FABM/BFM continue from restart
files.

This means:

- ocean, sea-ice, and biogeochemical state evolve continuously;
- atmospheric forcing repeats annually;
- the experiment is not a historical simulation with evolving atmospheric
  conditions.

## Storage recommendations

Do not store large external data, restart files, or diagnostic output in the
Git checkout or commit them to Git.

A recommended layout is:

```text
MOM6-examples/                 source and small text configuration
datasets/                      shared read-only external input data
/scratch/<user>/om1_run/
  RESTART/                     generated MOM6/SIS2/FABM restart files
  OUTPUT/                      generated diagnostic NetCDF files
```

Link mutable run directories to scratch:

```bash
export CASE_DIR=/absolute/path/to/MOM6-examples/ice_ocean_SIS2/OM_1deg_fabm
export RUN_ROOT=/scratch/$USER/mom6_fabm_runs/om1

mkdir -p "$RUN_ROOT/RESTART" "$RUN_ROOT/OUTPUT"

ln -sfn "$RUN_ROOT/RESTART" "$CASE_DIR/RESTART"
ln -sfn "$RUN_ROOT/OUTPUT" "$CASE_DIR/OUTPUT"
```

## Related pages

- [Installation and builds](Installation-and-builds)
- [YAML, NetCDF initial conditions, and restarts](YAML-NetCDF-initial-conditions-and-restarts)
- [BFM and iron-enabled BFM](BFM-and-iron-enabled-BFM)
- [Full reproducibility tutorial](https://github.com/MinahilAB/MOM6-examples/blob/fabm-port-examples/docs/FABM_BFM_TUTORIAL.md)