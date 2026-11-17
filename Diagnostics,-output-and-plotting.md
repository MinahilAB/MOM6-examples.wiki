# Diagnostics, output, and plotting

This page explains how MOM6 writes FABM/BFM diagnostics, how to interpret the
resulting NetCDF files, and how to prepare figures for technical verification
and scientific analysis.

MOM6 writes only fields registered in `diag_table`. A field existing in FABM
or BFM is not automatically written to disk.

## Diagnostic workflow

```text
FABM/BFM YAML declares states and diagnostics
        ↓
MOM6 bridge registers available tracer and diagnostic fields
        ↓
diag_table selects fields and output schedule
        ↓
MOM6 writes NetCDF diagnostic streams
        ↓
NetCDF tools and Python scripts inspect and plot outputs
```

The field names in `diag_table` must exactly match names registered by MOM6.
Names depend on the selected FABM/BFM YAML configuration.

## Diagnostic-table basics

A `diag_table` contains:

1. a file definition;
2. one or more field definitions;
3. output frequency and averaging information.

A typical MOM6 diagnostic file definition is:

```text
"ocean_bfm_%4yr_%3dy", 1, "days", 1, "days", "Time", 1, "years"
```

The exact syntax depends on the FMS/MOM6 version. The file name must contain a
valid timestamp string such as `%4yr` or `%3dy` when the diagnostic manager
expects time-stamped output.

A field definition typically identifies:

```text
model component
field name
output variable name
output file stream
time averaging option
```

Use the tracked template fragments as starting points:

```text
tools/fabm/templates/diag_table.npzd
tools/fabm/templates/diag_table.bfm
```

Do not blindly replace an existing case `diag_table`: retain the physical,
sea-ice, and diagnostic fields needed by the original configuration.

## Recommended NPZD diagnostics

For a four-state NPZD test, begin with:

| MOM6/FABM field | Meaning |
|---|---|
| `npzd_nut` | Nutrient concentration |
| `npzd_phy` | Phytoplankton concentration |
| `npzd_zoo` | Zooplankton concentration |
| `npzd_det` | Detritus concentration |
| `fabm_npzd_nut_source` | FABM nutrient source tendency |
| `fabm_npzd_phy_source` | FABM phytoplankton source tendency |
| `fabm_npzd_zoo_source` | FABM zooplankton source tendency |
| `fabm_npzd_det_source` | FABM detritus source tendency |
| `fabm_npzd_PAR` | Photosynthetically active radiation |
| `fabm_npzd_PPR` | Primary production rate |
| `fabm_npzd_NPR` | Net production rate, where provided by the selected model |

The precise diagnostic names are YAML/model dependent. Confirm them in the
model log or available-diagnostics file before adding them to `diag_table`.

## Recommended BFM diagnostics

A full BFM configuration can expose many state variables. Start with a compact
set rather than writing every state at high frequency.

Useful fields include:

| Field category | Examples |
|---|---|
| Inorganic nutrients | nitrate, phosphate, silicate, dissolved iron |
| Oxygen and carbon | oxygen, dissolved inorganic carbon, alkalinity-related states where applicable |
| Plankton | selected phytoplankton and zooplankton pools |
| Organic matter | selected particulate or dissolved organic pools |
| Integrated indicators | total chlorophyll |
| Physical drivers | temperature, salinity, shortwave radiation, mixed-layer diagnostics |
| Process rates | selected source tendencies, primary production, PAR |

In the tested iron-BFM workflow, examples include:

```text
N1_p
N3_n
N5_s
N7_f
O2_o
O3_c
fabm_total_chlorophyll
```

The complete state list depends on the active BFM YAML. Verify names before
adding a field to `diag_table`.

## Output frequency and averaging

Choose output frequency based on the question being asked.

| Run type | Recommended output |
|---|---|
| One- to three-day smoke test | Daily instantaneous output |
| Short NPZD/KPP process test | Hourly or daily output, depending on timestep and process |
| One-year BFM experiment | Monthly means or monthly snapshots |
| Multi-year BFM experiment | Monthly output in separate annual files; annual means for summary figures |
| Scaling benchmark | No diagnostic output, or minimal output only |

A very short run with monthly output can produce only NetCDF fill values:
the simulation may finish before the first scheduled sampling time. Always
inspect the `Time` coordinate before concluding that a field is empty.

High-frequency output of every BFM state can generate extremely large files
and severely affect I/O performance. Keep scaling benchmarks free of
unnecessary output.

## Output, restart, and geometry files

A typical coupled case creates several classes of files:

| File or directory | Purpose |
|---|---|
| `OUTPUT/` | Diagnostic NetCDF streams selected by `diag_table` |
| `RESTART/` | MOM6, SIS2, and coupler restart state needed to continue a run |
| `ocean_geometry.nc` | Horizontal tracer-grid coordinates, bathymetry, wet mask, and cell area |
| `Vertical_coordinate.nc` | MOM6 layer-centre and interface depths |
| `sea_ice_geometry.nc` | Sea-ice grid geometry for coupled cases |
| `ocean.stats` | Standard model conservation and stability diagnostics |
| `available_diags.*` | List of diagnostics registered by the executable |

Generated geometry, output, and restart files should normally be written to
scratch storage rather than committed to Git.

## Basic NetCDF inspection

Inspect file structure:

```bash
ncdump -h OUTPUT/ocean_bfm__1958_032.nc
```

List variables with NCO:

```bash
ncks -m OUTPUT/ocean_bfm__1958_032.nc | less
```

Inspect a small subset:

```bash
ncks -H -C -v bfm_N3_n \
  -d Time,0,0 -d zl,0,0 -d yh,100,105 -d xh,150,155 \
  OUTPUT/ocean_bfm__1958_032.nc
```

For interactive exploration:

```bash
ncview OUTPUT/ocean_bfm__1958_032.nc
```

A uniform colour in `ncview` is not automatically an error. It can occur when:

- the selected field has weak horizontal variation;
- the display range is dominated by a few extreme values;
- the selected layer is nearly uniform;
- a short test has not yet developed spatial structure;
- the viewer is showing fill values or land cells.

Check numerical minima, maxima, masks, and selected point values before
interpreting a visualisation.

## Basic Python inspection

Use `xarray` to inspect dimensions and finite values:

```python
import numpy as np
import xarray as xr

ds = xr.open_dataset("OUTPUT/ocean_bfm__1958_032.nc")
field = ds["bfm_N3_n"]

print(field.dims, field.shape)
print(field["Time"].values)

valid = field.where(np.isfinite(field))
print(float(valid.min()), float(valid.max()))
```

NetCDF fill values may appear as very large numbers such as:

```text
9.96921e+36
```

Mask these values before computing statistics or plotting. `xarray` normally
converts recognized fill values to `NaN` automatically.

## Surface maps

For a global MOM6 tripolar grid, use the two-dimensional tracer-cell
coordinates from `ocean_geometry.nc`:

```text
geolon
geolat
wet
```

Do not assume that nominal one-dimensional `xh` and `yh` coordinates describe
the physical grid correctly north of the tripolar transition. Use `geolon` and
`geolat` with the `wet` mask when making global maps.

Recommended map products include:

- annual-mean surface nitrate;
- annual-mean surface phosphate;
- annual-mean surface dissolved iron;
- annual-mean total chlorophyll;
- initial-condition maps before and after regridding;
- model-versus-observation side-by-side maps.

For a multi-year experiment, state clearly whether a figure represents:

- one monthly output;
- the final simulation year;
- an annual mean;
- a mean across all years;
- an instantaneous final record.

## Vertical sections and transects

A section plot uses a fixed longitude or latitude and displays concentration
against depth and the remaining horizontal coordinate.

Useful examples include:

- Atlantic meridional section;
- Pacific meridional section;
- Indian Ocean meridional section;
- depth-dependent nitrate or phosphate distribution;
- vertical chlorophyll structure.

Use the MOM6 wet mask and actual tracer-cell coordinates. Stop each transect
before it crosses a coastline, otherwise land/fill values can create artificial
sharp gradients or apparent discontinuities.

For annual model summaries, averaging all monthly records from the final year
is generally more representative than using one final snapshot. Use an
instantaneous output only when studying a transient event.

## Comparing model fields with observations

A comparison plot should use compatible units, masks, depth definitions, and
time averaging. For example:

- compare surface nutrients with WOA climatology;
- compare surface total chlorophyll with satellite monthly or annual products;
- compare vertical nutrient sections with WOA section fields.

A side-by-side plot is often more appropriate than a formal difference map for
an early technical configuration. Difference maps imply a degree of
scientific calibration and uncertainty assessment that may not yet be
available.

When comparing with observations, document:

- model averaging period;
- observation time period;
- unit conversions;
- masks and missing-value handling;
- interpolation/regridding choices;
- known forcing and initialization limitations.

## Related pages

- [YAML, NetCDF initial conditions, and restarts](YAML-NetCDF-initial-conditions-and-restarts)
- [BFM and iron-enabled BFM](BFM-and-iron-enabled-BFM)
- [Copernicus preprocessing](Copernicus-preprocessing)
- [Troubleshooting](Troubleshooting)
- [Full reproducibility tutorial](https://github.com/MinahilAB/MOM6-examples/blob/fabm-port-examples/docs/FABM_BFM_TUTORIAL.md)