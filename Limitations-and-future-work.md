# Limitations and future work

The MOM6--FABM bridge provides a generic, functional mechanism for coupling
FABM interior biogeochemistry to MOM6 transport, diagnostics, and restarts.
The current implementation is suitable for technical experiments, workflow
development, and scientifically focused studies after configuration-specific
validation.

This page distinguishes present implementation limits from future development
priorities.

## Current capabilities

The bridge currently supports:

- dynamic registration of FABM interior state variables as MOM6 tracers;
- MOM6 transport of FABM/BFM tracer concentrations;
- FABM biological source tendencies;
- MOM6 restart handling for interior FABM state variables;
- selected FABM diagnostics;
- surface and bottom fluxes applied to interior tracer states;
- FABM relative vertical movement with CFL protection;
- MOM6 shortwave forcing and SIS2 ice-area fraction for compatible coupled
  light calculations;
- YAML default initialization and complete NetCDF cold-start files;
- full BFM and iron-enabled BFM technical configurations.

## Current limitations

### Surface- and bottom-attached FABM states

The primary missing capability is support for state variables attached directly
to the sea surface or sea floor.

These are different from surface or bottom fluxes into a three-dimensional
interior tracer. Attached states require dedicated MOM6 two-dimensional arrays,
allocation, update calls, diagnostics, restart registration, and appropriate
coupling semantics.

This work is not yet implemented. Configurations requiring benthic biomass,
surface films, sediment pools, or other attached state variables cannot yet be
used without extending the bridge.

### Density and equation-of-state assumptions

The current bridge uses the available MOM6 reference-density treatment.
Configurations that require a specific in-situ density definition require a
dedicated equation-of-state connection and validation.

### Scientific validity is configuration dependent

A technically stable run does not by itself validate:

- ecosystem parameters;
- biogeochemical rates;
- nutrient/chlorophyll distributions;
- mass conservation of every ecological subsystem;
- atmospheric forcing quality;
- initial-condition uncertainty;
- observational agreement.

Each configuration needs its own scientific calibration, sensitivity analysis,
and comparison with independent observations.

### Repeated annual atmospheric forcing

Multi-year restart experiments can evolve ocean, sea ice, and BFM state
continuously while repeating a padded annual atmospheric forcing cycle.

This is useful for technical testing and equilibration-style experiments, but
it is not a historical multi-year atmosphere/ocean simulation. A more
realistic experiment requires time-varying forcing across the target period or
an atmosphere-coupled model configuration.

### I/O and computational cost

Full BFM is substantially more expensive than NPZD because it includes many
state variables, interactions, diagnostics, and—in some configurations—rapid
vertical movement.

High-frequency output of all BFM fields can dominate filesystem use and
runtime. Large tests need careful output selection, scratch storage, and
scaling analysis.

## Priority future work

### 1. Surface- and bottom-attached state support

Implement generic support for FABM two-dimensional surface and bottom states:

- query attached state-variable counts from FABM;
- allocate MOM6-side arrays;
- pass state data to FABM;
- update states consistently in time;
- register diagnostic fields;
- include states in restart files;
- test with an FABM model that requires attached states.

This is the most important functional extension beyond the current
interior-state bridge.

### 2. Automated regression tests

Develop portable automated tests covering:

- compilation against standard FABM;
- compilation against BFM and iron-enabled BFM;
- short ocean-only NPZD run;
- short coupled MOM6--SIS2 FABM run;
- BFM smoke test;
- NetCDF initial-condition regression;
- restart continuation;
- diagnostic finite-value checks.

The tests should use small grids and synthetic inputs so that they can run in
continuous integration or on a small development allocation.

### 3. Scientific validation

Perform systematic validation against observations:

- surface nitrate, phosphate, silicate, and iron climatologies;
- satellite chlorophyll products;
- oxygen and carbon-system observations;
- Atlantic, Pacific, and Indian Ocean nutrient sections;
- seasonal and interannual variability;
- mass-budget and conservation diagnostics.

Validation should distinguish model deficiencies from uncertainty in forcing,
initial conditions, observations, and mapping choices.

### 4. Improved forcing or atmosphere coupling

For more realistic multi-year simulations, use:

- time-varying atmospheric forcing covering the full simulation period; or
- a compatible coupled atmosphere--land--ocean--sea-ice configuration.

This requires separate evaluation of coupling strategy, computational cost,
and reproducible input-data availability.

### 5. Longer BFM experiments

Future BFM experiments should investigate:

- spin-up length;
- parameter sensitivity;
- iron limitation and nutrient cycling;
- stability across seasonal cycles;
- restart reproducibility;
- sensitivity to initial conditions;
- sensitivity to atmospheric and light forcing.

Longer runs should be introduced gradually, beginning with verified short
tests and compact diagnostics.

### 6. Performance and I/O optimisation

Future HPC work should include:

- repeated strong-scaling measurements on multiple systems;
- memory-per-rank analysis;
- I/O profiling;
- optimized diagnostic schedules;
- restart/output compression strategy;
- assessment of thread-level parallelism where supported;
- comparison of NPZD, compact BFM, and full BFM computational cost.

## Reproducibility principles

Every experiment should archive:

- MOM6, MOM6-examples, SIS2, FABM, and BFM revisions;
- compiler, MPI, NetCDF, and module environment;
- build command and linker settings;
- YAML configuration;
- MOM6 namelists and diagnostic table;
- initial-condition provenance and mapping files;
- forcing-file provenance;
- job script, layout, rank count, and runtime;
- restart and output naming conventions.

## Related pages

- [Installation and builds](Installation-and-builds)
- [YAML, NetCDF initial conditions, and restarts](YAML-NetCDF-initial-conditions-and-restarts)
- [BFM and iron-enabled BFM](BFM-and-iron-enabled-BFM)
- [Copernicus preprocessing](Copernicus-preprocessing)
- [Diagnostics, output, and plotting](Diagnostics-output-and-plotting)
- [Troubleshooting](Troubleshooting)