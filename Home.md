# MOM6–FABM–BFM Port

This Wiki provides navigation for the MOM6–FABM bridge, coupled MOM6–SIS2
configurations, and BFM/iron-enabled BFM workflows maintained in this fork.

The bridge source is maintained in the
[MOM6 `fabm-port` branch](https://github.com/MinahilAB/MOM6/tree/fabm-port).
Reproducible coupled-case tools and examples are maintained in the
[MOM6-examples `fabm-port-examples` branch](https://github.com/MinahilAB/MOM6/tree/fabm-port-examples).

## Start here

- [Reproducibility tutorial](https://github.com/MinahilAB/MOM6-examples/blob/fabm-port-examples/docs/FABM_BFM_TUTORIAL.md)
- [MOM6 bridge documentation](https://github.com/MinahilAB/MOM6/blob/fabm-port/docs/FABM.md)
- [Coupled build and compatibility guide](https://github.com/MinahilAB/MOM6-examples/blob/fabm-port-examples/FABM_PORT.md)
- [Configuration templates and initial-condition tools](https://github.com/MinahilAB/MOM6-examples/tree/fabm-port-examples/tools/fabm)

## Supported workflows

1. Ocean-only MOM6–FABM with generic interior tracers.
2. Coupled MOM6–SIS2–FABM configurations.
3. NPZD technical tests.
4. BFM and iron-enabled BFM technical workflows.
5. NetCDF initial conditions, including a Copernicus regridding/mapping example.
6. Restart-based repeated-forcing multi-year experiments.

## Current limitation

FABM interior state variables are supported. FABM state variables attached
directly to the surface or sea floor are not yet implemented.
