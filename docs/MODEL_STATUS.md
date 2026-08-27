# Model status

| Model | Source selected | Portfolio action | Public-readiness |
|---|---|---|---|
| PFHE recuperator | `PFHE_RecuperatorV2.0.acmf` | Source cleanup + documented small variable corrections | Yes for thermal-model portfolio; qualify pressure drop |
| District heater | `DistrictHeater v1.0.acmf` | Source cleanup only; explicit assumptions | Yes as preliminary model |
| Precooler | `CoolerDesignV2.1_Pressure Drop Included PERFECTLY WORKING.acmf` | Extract final cooler model; source cleanup | Yes as preliminary model |
| Helium blower | `HeliumBlowerV1.0.acmf` | Source cleanup; equations retained | Yes with correlation/validation caveat |
| Compressor | `SteadyStateCompressor.acmf` | Report-consistent outlet-temperature revision | Yes only as clearly labelled revision; re-run in ACM before quoting outputs |
| Turbine | `SteadyStateTurbine.acmf` | Original was compressor-derived; reconstructed from final-report equation | Review required |
| Primary/secondary loop drafts | Working-folder loop models | Excluded | No — developmental/inconsistent equations |
