# Plate-Fin Recuperator

**Status:** Portfolio-ready for showcasing the thermal/geometry model; pressure-drop subsection remains an exploratory calculation and should not be presented as a validated plant pressure loss.

This Aspen Custom Modeler model represents the recuperator in the HTGR closed Brayton-cycle study. The submitted work models two helium sides and includes core geometry, free-flow area, mass velocity, viscosity, Reynolds number, offset-strip-fin `j` and `f` correlations, heat-transfer coefficients, fin efficiency, overall surface efficiency, wall resistance, `UA`, `NTU`, effectiveness-based heat duty, and outlet temperature.

## Portfolio changes

The public-facing source is separated from Aspen-generated `SystemData`. Small source-level corrections are documented in `../../docs/CHANGE_LOG.md`, including use of the secondary-side geometric/Prandtl variables where the original code referenced the primary-side variable and use of the updated recuperator outlet temperature in the primary outlet-density expression.

The submitted model used `effectiveness = 0.62` from a graphical method; this is retained as a study assumption rather than replaced with a new method.

## Important limitation

The working file used a 10-bar property-correlation pressure while another compressor model in the assignment used 70 bar. The report does not clearly reconcile those values. Treat `P_ref` as a configurable study input and do not quote the exploratory PFHE pressure-drop result without revalidation.
