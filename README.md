# HTGR Energy-Conversion Models in Aspen Custom Modeler

A compact engineering portfolio built from an MSc research assignment on a **50 MWth High-Temperature Gas-Cooled Reactor (HTGR)** coupled to a closed recuperated Brayton-cycle cogeneration system for electricity and district heating.

The focus of this repository is the **custom component modelling implemented in Aspen Custom Modeler (ACM)** rather than the large working directory used during the research project.

## Models

| Component | What it demonstrates | Status |
|---|---|---|
| Plate-fin recuperator | Compact-HX geometry, Reynolds number, offset-fin correlations, fin efficiency, UA/NTU, heat duty and exploratory pressure drop | Strong portfolio model; pressure-drop output needs revalidation |
| District heater | Shell-and-tube sizing, LMTD, duty, tube count, helium flow and tube-side pressure drop | Portfolio-ready preliminary model |
| Precooler | Shell-and-tube sizing and pressure-drop workflow at cooler conditions | Portfolio-ready preliminary model |
| Helium blower | Pressure-loss compensation, helium properties, shaft/motor power and specific-speed workflow | Portfolio-ready with stated correlation limitations |
| Compressor | Inlet-temperature sweep and power calculation | Report-consistent portfolio revision; re-run before new numerical claims |

## Why only these files?

The original research workspace contained many developmental versions plus Aspen `.snp`, `.bak` and `.tsnp` state files, downloaded papers, installers and old copies. Those are intentionally excluded. A portfolio repository should show the engineering logic, not reproduce the entire working directory.

## Research context

The assignment investigated an HTGR cogeneration system with helium as the working fluid. The final report states a 50 MWth reactor, approximately 25 kg/s helium flow, a closed recuperated Brayton cycle, and modern district-heating temperatures. It also states that original ACM design codes were developed for the recuperator, district heater and helium blower.

## Important provenance note

This repository distinguishes between:

- **source-only cleanup** — Aspen-generated project metadata/state removed while the submitted governing equations are retained; and
- **portfolio revision/reconstruction** — a model was changed to match an equation stated in the final report or reconstructed because the saved working file was incomplete.

See `docs/CHANGE_LOG.md` and each model README. No silent correction of the submitted research is intended.

## Software

The source uses Aspen Custom Modeler syntax. AspenTech software is proprietary and is **not distributed** here. These files are source examples from the engineering study and have not been recompiled in ACM after the portfolio cleanup in this package.

## Report

The full research-assignment report is intentionally not bundled in this generated package. Before adding a report publicly, review it for personal identifiers, third-party figures and any material that should not be redistributed. See `report/README.md`.

## Not for design use

These are academic/preliminary engineering models. They are provided as portfolio evidence of modelling methodology and should not be used for nuclear-system or equipment design without independent verification, validated properties, appropriate codes/standards and qualified engineering review.

## Turbine

A turbine reconstruction exists in the full-audit package but is intentionally excluded from this public-ready package pending validation of the report's turbine-temperature inconsistency.
