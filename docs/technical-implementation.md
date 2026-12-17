# Technical implementation

## Project source

AERIS uses Microsoft's Power BI Project format (`.pbip`) with enhanced PBIR JSON report definitions and a TMDL semantic model. These are text-based source artifacts, not screenshots. The report includes six pages at the approved 1920 × 1120 canvas design contract.

### Semantic model

The five TMDL tables are `Passengers`, `Services`, `Journey`, `DelayBands`, and `MixGroups`. `Passengers` is the respondent-level fact source; the remaining tables define domain and comparison axes. `Services` has 14 ordered questionnaire attributes. `Journey` defines Booking, Ground, Cabin, and Arrival grouped service concepts. `DelayBands` defines the report's binning context and `MixGroups` supports cohort compositions. The model source includes 235 declared DAX measures in V5-E; that is a **source count**, not a per-measure runtime sign-off.

### Transform layer

`DataRoot` is an explicit Power Query parameter. Power Query loads and types the original CSV and constructs the table inputs. Portable reproduction requires updating the parameter on each machine, not committing the author's absolute Windows path as though it were universal.

### Measure and display layer

DAX drives selection-aware calculations: respondent denominators; satisfaction and score summaries; attribute/cabin comparisons; matched delay pairs; absent comparison groups; zero-rating sensitivity. Deneb embeds Vega specifications as `jsonSpec` in PBIR `visual.json` objects. Several custom displays are generated from the same semantic measures rather than hard-coded visual screenshots.

The evidence inspector on Page 03 uses service selection to change the interpreted attribute while preserving the cohort denominator where that is the analytical contract. The Page 05 mirrored delay chart uses a shared numeric scale for arrival and departure; its final corrected geometry is preserved in the author's local project.

### Packaging policy

Only the **latest corrected Windows PBIP project** is an acceptable code artifact for release. The earlier source ZIP is a historical implementation candidate and must not be promoted in its place. Retain the author's original Page 01 alignment, the scoped approved presentation-only baseline revision, and Page 03/05 hotfixes. Do not re-run historical page generators.

Local cache and machine-specific settings are excluded by `.gitignore` as recommended in [Microsoft's PBIP documentation](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-overview). Registered static resources and custom-report JSON definitions must remain intact.
