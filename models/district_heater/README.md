# District-Heating Heat Exchanger

**Status:** Portfolio-ready as a preliminary shell-and-tube sizing model, with assumptions stated.

The model calculates LMTD, helium-side heat duty, required heat-transfer area, a continuous tube-count sizing estimate, total tube-side flow area, helium mass velocity, density, velocity, viscosity, Reynolds number, and tube-side pressure drop.

The model is intentionally presented as a **preliminary engineering sizing calculation**, matching the framing of the research assignment. `N_tubes` is continuous inside the equation-oriented model; an actual design would round/select a discrete tube count and iterate the geometry. The 10-bar pressure is the submitted property-correlation input and is not asserted here to be the pressure of every loop in the overall plant.
