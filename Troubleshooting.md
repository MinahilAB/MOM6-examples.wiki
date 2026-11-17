# Troubleshooting

This page collects common MOM6--FABM--BFM build, input-data, runtime, and
output problems. Preserve the first fatal message, active configuration files,
batch script, module list, and source revisions before changing anything.

## General checks

Before diagnosing a failure, record:

```bash
git -C /path/to/MOM6 rev-parse HEAD
git -C /path/to/MOM6-examples rev-parse HEAD
git -C /path/to/MOM6-examples/src/SIS2 rev-parse HEAD

module list
which mpiifort
nc-config --all
nf-config --all
```

Check that the executable is the expected one:

```bash
readlink -f ./MOM6
test -x ./MOM6
```

Check the active FABM settings:

```bash
grep -nE 'USE_FABM_TRACERS|FABM_CONFIG_FILE|FABM_INITIAL|MAX_FIELDS|FABM_' MOM_override
```

## Build and linking problems

| Symptom | Cause | Resolution |
|---|---|---|
| `fabm.mod` not found | `FABM_ROOT` points to source/build directory instead of installed prefix. | Set `FABM_ROOT` to the CMake install prefix containing `include/fabm.mod`. |
| `libfabm` not found | FABM was not installed, or library is in `lib64` rather than `lib`. | Verify the installation and let `build_fabm_sis2.sh` detect the library location. |
| Undefined `adj_*` symbols | BFM/OGS dependency `libadj` was not linked. | Build FABM against the matching BFM source and ensure `libadj` is installed beside `libfabm`. |
| Undefined `mpi_*` symbols at link | MPI dependency was dropped by the linker. | Add platform-specific MPI libraries, for example `-lmpifort -lmpi`, after FABM libraries in the build wrapper. |
| Missing `libnetcdff.so` at launch | Build and batch-job environments differ. | Load the same compiler, MPI, NetCDF-C, and NetCDF-Fortran modules in the job script. |
| `runoff_carbon` compile error in SIS2 driver | MOM6 bridge and SIS2 source revisions are incompatible. | Initialise the SIS2 submodule pinned by `fabm-port-examples`; do not mix newer SIS2 source with the tested bridge without porting the interface. |
| FMS or SIS2 source file missing during build | Build wrapper paths are invalid for an external build directory or submodules are absent. | Run `git submodule update --init --recursive`; use the tracked `build_fabm_sis2.sh`. |

## Runtime configuration problems

| Symptom | Cause | Resolution |
|---|---|---|
| `FABM_CONFIG_FILE found with multiple inconsistent definitions` | Different values occur in `MOM_input`, `MOM_override`, or another included file. | Keep one active definition, normally in case-specific `MOM_override`. |
| FABM configuration reports a missing parameter | The YAML is incomplete for its BFM/OGS source revision. | Use the matching tracked YAML or add the required parameter after consulting BFM documentation. |
| FABM reports missing `ice_area_fraction` | A light configuration requires ice fraction but the host did not supply it. | Use the compatible SIS2 source and coupled executable, or set an explicit fallback only for a justified idealized test. |
| `MAX_FIELDS` or too-many-restart-fields error | Full BFM registers more fields than MOM6 allows. | Set `MAX_FIELDS = 128` or a larger value requested by MOM6. |
| `mpp_domains_stack overflow` | FMS stack too small for ranks, layout, and field count. | Increase `domains_stack_size` in `input.nml` consistently on all ranks. |
| Vertical-movement CFL fatal error | Sinking velocity, timestep, or thin layers require too many substeps. | Reduce timestep or sinking speed, review thin-layer handling, then adjust `FABM_MAXIMUM_VERTICAL_SUBSTEPS` if justified. |
| Job appears stuck during BFM initialization | Full BFM is expensive, excessive logging may occur, or memory/I/O is limiting. | Start with a short smoke test, reduce rank-local output, check scheduler memory use, and confirm the first FABM profile message appears. |

## Input-data and initialization problems

| Symptom | Cause | Resolution |
|---|---|---|
| `PTEMP` or `SALT` not found | OM1 settings use old WOA05 names with WOA13 files. | Apply `MOM_input.woa13_z_initialization`. |
| `MPP_OPEN` cannot open an input file | Broken `INPUT` symbolic link or absent archive. | Use `readlink -e INPUT/<file>` to verify the resolved path. |
| Atmospheric forcing time-range error | Short JRA sample is being used beyond its few-day coverage. | Use annual padded forcing for year-long experiments. |
| FABM variable not found in IC file | The NetCDF initial-condition file lacks an active YAML state. | Include every active interior state, or regenerate using YAML defaults for unmapped BFM states. |
| Initial-condition output contains `NaN` | Source missing values or mask handling failed during preprocessing. | Inspect source mask, regridded fields, fill values, and only assess valid ocean cells. |
| Iron concentration is 1000 times too large/small | `mmol m-3` and `umol m-3` units were confused. | Verify metadata and apply the documented conversion only when appropriate. |
| Restart run reuses YAML values | Restart input directory or `input_filename = 'r'` is wrong. | Point `restart_input_dir` to the previous `RESTART` directory and use restart mode. |

## Output and filesystem problems

| Symptom | Cause | Resolution |
|---|---|---|
| NetCDF `Disk quota exceeded` | Geometry, output, restart, or diagnostics are written in the source checkout. | Link `OUTPUT` and `RESTART` to scratch storage. |
| `available_diags.*` fills the home filesystem | MOM6 writes diagnostic metadata in the case directory. | Run from a scratch-backed case directory or direct this metadata to a suitable writable location. |
| Output contains only fill values | No output time occurred, requested field is not registered, or selected cells are land. | Check `diag_table`, time coordinate, field names, and wet mask. |
| Diagnostic file-name error regarding `%` | Timestamped diagnostic stream has an invalid file definition. | Use a valid MOM6/FMS timestamp pattern such as `%4yr` and `%3dy`. |
| `diag_table` parsing error | File/field definition syntax is invalid. | Compare with a known working table and add fields incrementally. |
| Output unexpectedly huge | Too many BFM variables or excessive output frequency. | Write a compact diagnostic set at daily/monthly frequency; avoid full hourly BFM output. |

## MPI layouts and scheduler problems

The product of `MOM_layout` must equal the requested MPI task count.

Examples:

| MPI ranks | Example layout |
|---:|---|
| 16 | `4,4` |
| 240 | `15,16` |
| 480 | `24,20` |
| 960 | `30,32` |

A valid mathematical product is necessary but may not be sufficient. The
layout must also be compatible with the grid dimensions and available memory.

When a scheduler job fails, inspect:

```bash
squeue -u "$USER"
sacct -j <jobid> --format=JobID,State,Elapsed,AllocTRES,MaxRSS
```

Use the scheduler’s actual job output and error files, not only terminal
output from submission.

## Related pages

- [Installation and builds](Installation-and-builds)
- [OM1 external input data](OM1-external-input-data)
- [YAML, NetCDF initial conditions, and restarts](YAML-NetCDF-initial-conditions-and-restarts)
- [BFM and iron-enabled BFM](BFM-and-iron-enabled-BFM)
- [Copernicus preprocessing](Copernicus-preprocessing)