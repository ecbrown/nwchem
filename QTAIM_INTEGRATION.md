# QTAIM integration plan

Status: planning only. This file records an integration path; it does not add a QTAIM exporter or claim that NWChem output has been validated by QTAIM.

## Existing native route

NWChem already has an AIMFILE writer. The `property` input keyword `aimfile` is stored as `prop:aimfile` and dispatches to `waimfile` (`src/property/prop_input.F`, `src/property/prop.F`, `src/property/waimfile.F`). `set prop:nowfx F` selects WFX output; the default selects WFN (`doc/user/property.tex`). `waimfile` reads the molecular orbitals from `prop:vectors`, then the theory's output-vector setting, then the default `movecs` file.

The independent native density route is `task dplot` with `vectors`, `limitxyz`, `gaussian`, and `output` controls (`doc/user/dplot.tex`). Its MO path reads the same vector file and forms the AO density through `Get_Dens` and `DMat` (`src/dplot/dplot.F`, `src/dplot/get_dens.F`). Use matching geometry, basis, state, and orbitals when comparing it with a WFX density.

## First acceptance cases

1. All-electron water: record charge, multiplicity, geometry, method, basis, convergence, and the exact vector file. Generate WFX through `property`/`aimfile` and `set prop:nowfx F`; compare the density read from WFX with NWChem's native DPlot density at identical points and verify the integrated electron count. Check the WFX against the [QTAIM WFX 3.0 extended-tag contract](https://github.com/ecbrown/QTAIM/blob/master/CONVENTIONS.md#44-qtaim-wfx-30-extended-tags).
2. ECP/EDF: run as a separate case. Establish which core and valence density the selected Hamiltonian and native output represent, and verify electron-count and density semantics independently before accepting the WFX path for that model.

Only after these checks should a QTAIM-specific adapter or example be proposed. Keep the all-electron and ECP/EDF evidence separate.
