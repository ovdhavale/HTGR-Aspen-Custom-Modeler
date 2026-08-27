# Portfolio change log

This file records differences between the working-folder ACM sources and the portfolio versions.

## PFHE recuperator

The selected working source is `PFHE_RecuperatorV2.0.acmf`.

Documented portfolio edits:

1. Secondary-side volume uses `b_He2` rather than the primary-side `b_He1`. In the submitted saved case both values were equal, so this was a variable-consistency correction rather than a change in that case's numerical geometry.
2. Secondary-side heat-transfer coefficient uses `Pr2` rather than `Pr1`. The final report states the side-generic relation `h = j G Cp / Pr^(2/3)`.
3. Primary outlet density uses the updated recuperator outlet temperature `Trecu_OUT` rather than the older preliminary `THe1_OUT` value.
4. The pressure-drop subsection is kept explicitly exploratory. The submitted project uses a 10-bar property-correlation pressure, while another assignment compressor model uses 70 bar. The report does not clearly reconcile these as one loop pressure basis.
5. Aspen-generated `SystemData`, snapshots and saved flowsheet state are removed.

The effectiveness value of 0.62 is retained because the submitted report says it was obtained graphically; no new effectiveness model was silently substituted.

## District heater

- Source-only extraction from `DistrictHeater v1.0.acmf`.
- Aspen-generated project state removed.
- Comments clarify that the tube count is a continuous sizing output and the 10-bar property value is a submitted-study input.
- Governing equations otherwise retained.

## Precooler

- Selected `CoolerDesignV2.1_Pressure Drop Included PERFECTLY WORKING.acmf` from the multiple cooler versions.
- The actual `Model CoolerDesign` block was extracted; an earlier `Structure CoolerProps` and Aspen-generated state were not carried into the public source.
- Governing equations retained; assumptions clarified.

## Helium blower

- Selected `HeliumBlowerV1.0.acmf`; the alternate plotting copy mainly changes a pressure-drop case.
- Aspen-generated state removed.
- Submitted study equations retained. Because the report/source do not provide complete citations for every specific-speed and compressible relation, the README labels them for revalidation rather than silently replacing them.

## Compressor

- The original ACM source uses an outlet-temperature expression that differs from the final report.
- Portfolio revision follows the final-report equation `T2/T1 = PR^((kappa-1)/(kappa*eta_comp))` and its compressor power definition.
- This is labelled a revision and should be re-run in ACM before claiming revised numerical results.

## Turbine

- The saved `SteadyStateTurbine.acmf` contains a compressor model and compressor-derived uncompiled section. It is not treated as a finished turbine model.
- A portfolio reconstruction is provided from the turbine equation stated in the final report.
- The report's listed turbine equation/parameters and the fixed `T5 = 796.87 K` used in its Python appendix are not numerically reconciled. This remains an open validation item.

## Excluded developmental loops

`PrimaryLoopV1.0/V1.1` and `SecondaryLoopV1.0/V1.1` are excluded from the public model set. They are useful evidence of experimentation with ports/loop logic, but contain developmental equations and do not improve the portfolio compared with the standalone component models.
