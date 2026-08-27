# Steady-State Compressor

**Status:** Portfolio revision; equation aligned with the final research-assignment report, but re-run in Aspen Custom Modeler before presenting new numerical outputs.

The original ACM file demonstrates a useful `ComponentList` loop for sweeping compressor inlet temperature. However, its outlet-temperature expression differs from the compressor equation stated in the final report.

The portfolio file uses the final-report relation

`T_out / T_in = PR^((kappa - 1)/(kappa * eta_pol))`

and retains the 25 kg/s helium flow, pressure-ratio concept, and compressor-power calculation. This is explicitly a **report-consistent revision**, not a claim that the submitted ACM file originally contained this exact expression.
