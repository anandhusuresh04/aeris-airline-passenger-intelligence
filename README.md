<div align="center">

![AERIS cinematic hero — airline passenger intelligence](assets/brand/aeris-cinematic-hero.jpg)

**SIX ANALYTICAL CHAPTERS  ·  ONE PASSENGER EXPERIENCE  ·  EVIDENCE BEFORE INTERVENTION**

[Explore the six chapters](#the-six-chapters) &nbsp;·&nbsp; [Research findings](#signals-worth-investigating) &nbsp;·&nbsp; [Technical architecture](#under-the-surface) &nbsp;·&nbsp; [Research integrity](#what-the-data-cannot-establish) &nbsp;·&nbsp; [Reproduce](#opening-the-studio)

</div>

# AERIS

### Airline Passenger Intelligence — a research-led Power BI studio

> **An airline's satisfaction score is not an explanation.** It compresses different cabins, customer histories, travel purposes, service attributes and delay experiences into one percentage. AERIS unfolds those layers, then asks what can *actually* be concluded from the available evidence.

AERIS is an independently designed **six-page passenger intelligence product** built in **Power BI Desktop**. It analyses a public passenger-satisfaction survey, but presents the findings as a connected investigation rather than a collection of unrelated charts. Each page answers a different research question; shared slicers, conditional DAX measures and custom **Deneb/Vega** components connect the evidence across the studio.

**AERIS Airlines is a fictional visual identity.** This is a portfolio research product, not work commissioned by or reporting operational results for an actual airline. The dataset contains survey records, not verified airline financial or operational records.

---

## The numbers on the departure board

| Survey records | Satisfied | Mean arrival delay | Overall service rating |
|:--|:--|:--|:--|
| **129,880** | **43.45%** | **15.09 min** | **3.28 / 5** |
| Survey-row denominator | 56,428 satisfied records | 129,487 known arrivals | 1–5 primary-rating method |

**Data reconciliation:** 73,452 records are neutral/dissatisfied. Arrival delay is missing in **393** records. Service ratings require explicit treatment of zero/unavailable entries; the displayed 3.28/5 uses the primary 1–5 method. These are descriptive values calculated from the unfiltered source data, not modeled forecasts.

## The six chapters

Each image below is a **genuine, user-supplied Power BI Desktop capture**, cropped to the report area. Screenshots were captured during project review, so the checked-in images are documentation evidence, **not a claim that a fresh post-freeze export was performed**. No graph or numerical result in these images was recreated for this README. See [capture provenance](docs/screenshot-provenance.md).

<a id="chapter-01"></a>
### 01 · Executive Overview — establish the denominator

![Actual Power BI Desktop capture of AERIS Executive Overview](assets/screenshots/01-executive-overview.png)

**Question.** What is the composition of the surveyed population, and what do the headline measures hide? The opening view places passenger satisfaction alongside cabin mix, service ratings, travel purpose, delay bands and conditional comparison gaps. It is an orientation layer, not a diagnostic verdict.

**Read it as:** an entry point to segmentation. **Do not read it as:** a ranking of which action would cause the greatest satisfaction increase.

<a id="chapter-02"></a>
### 02 · Passenger Experience — the aggregate is not the segment

![Actual Power BI Desktop capture of AERIS Passenger Experience](assets/screenshots/02-passenger-experience.png)

**Question.** How do cabin class, travel purpose, age band and customer history change observed satisfaction? The comparison between Business and Economy is approximately **42.1 percentage points within business-purpose travel**, versus **1.5 points within personal travel**. Group counts are shown because the personal-travel Business cohort is much smaller. These are conditional associations, not an effect of upgrading a passenger.

<a id="chapter-03"></a>
### 03 · Service Quality Intelligence — open the black box

![Actual Power BI Desktop capture showing the fourteen-attribute Service Intelligence Atlas and Evidence Inspector](assets/screenshots/03-service-quality-intelligence.png)

**Question.** Which individual service attributes merit investigation, and how do ratings differ by cabin and satisfaction outcome? The custom fourteen-row atlas integrates cabin means, outcome means and signed gaps. A connected **Evidence Inspector** helps interrogate a selected attribute rather than treating the ranking as an automatic priority score.

Unfiltered **in-flight Wi-Fi averages about 2.81/5**, the lowest of the fourteen attributes under the primary rating method. **Online boarding is about 1.45 rating points higher among satisfied than other respondents.** Neither observation establishes that a particular intervention would cause an equivalent uplift.

<a id="chapter-04"></a>
### 04 · Passenger Journey — an analytical sequence, not an event log

![Actual Power BI Desktop capture of AERIS Passenger Journey](assets/screenshots/04-passenger-journey.png)

**Question.** How do grouped booking, ground, cabin and arrival service ratings compare across traveller cohorts? Four illustrated stages offer a way to navigate service families, with cabin, travel-purpose and customer-type comparisons below.

The photographs are atmospheric illustrations. **The source is not a timestamped customer journey**, and the four stage averages are not observations of a passenger progressing through events. “Arrival” refers to the baggage-handling service grouping, not a full arrival-process measurement.

<a id="chapter-05"></a>
### 05 · Delay Intelligence — severity, direction and uncertainty

![Actual Power BI Desktop capture of corrected AERIS Delay Intelligence](assets/screenshots/05-delay-intelligence.png)

**Question.** How do arrival and departure delay distributions compare, and what happens when both observations are known for the same record? The shared-scale mirrored bars make severity counts comparable; the paired-delay view separates reduced, unchanged and increased delay.

There are **129,487 known departure/arrival pairs**: **37,409** reduced, **61,058** unchanged, **31,020** increased. Within the **56,278 initially delayed** paired records, **66.5%** have reduced arrival delay. This is a descriptive delay-direction comparison—not proof of airline recovery effectiveness. The corrected severity-bar geometry and satisfaction-label placement were verified visually in Power BI Desktop.

<a id="chapter-06"></a>
### 06 · Strategic Intelligence — prioritize a question, not an ROI claim

![Actual Power BI Desktop capture of AERIS Strategic Intelligence](assets/screenshots/06-strategic-intelligence.png)

**Question.** Which investigation areas deserve deeper evidence collection, given the observed rates *and* the volume of affected records? The executive agenda foregrounds digital boarding, cabin disparities and delay exposure. The segment observatory avoids ranking solely by percentage.

**Returning Economy** accounts for **35,697 neutral/dissatisfied records**, or **48.6%** of all 73,452 unfavourable survey records. By contrast, **first-time Economy Plus** has a higher unfavourable *rate* (~92.0%) but only **842 records**. The operational research decision is whether to investigate scale, severity or both—not to assert a predicted return on investment.

---

## Signals worth investigating

| Evidence signal | What it reasonably suggests | What it does **not** demonstrate |
|:--|:--|:--|
| Business vs Economy satisfaction differs strongly overall, but the gap changes by travel purpose | Compare cabins within travel-purpose cohorts before acting | Causal benefit from changing cabin class |
| Wi-Fi is the lowest-rated of fourteen service attributes (2.81/5) | Investigate digital service experience and the distribution of ratings | That Wi-Fi investment will deliver a specific satisfaction uplift |
| Online boarding has a +1.45-point outcome-group rating gap | Examine usability, accessibility and segment differences | That improving boarding by one point changes outcomes by 1.45 points |
| Arrival-delay satisfaction is 47.4% with zero minutes vs 35.6% for 61+ minutes | Examine delay communications and passenger support | An isolated causal impact of delay duration |
| Returning Economy represents 48.6% of all unfavourable records | Prioritize a high-volume cohort for further segmentation | A validated intervention priority or revenue/ROI projection |

The governing distinction is **exposure ≠ risk ≠ causal impact**. AERIS is a decision-support research interface; it is not an experimentation platform, customer prediction system or live airline operations console.

## Under the surface

![AERIS source-to-interface technical architecture diagram](assets/brand/architecture.svg)

<details>
<summary><strong>Text-based architecture · click to expand</strong></summary>

```mermaid
flowchart LR
    A["Source CSV<br/>129,880 × 24"] --> B["Power Query<br/>Typed import and missingness"]
    B --> C[Passengers table]
    B --> H["Helper tables<br/>Services · Journey · DelayBands · MixGroups"]
    C --> D["TMDL semantic model<br/>DAX measures"]
    H --> D
    D --> E["Deneb + Vega<br/>Visual interactions"]
    D --> F["Power BI slicers<br/>Navigation and reset"]
    E --> G["PBIR · 6 pages"]
    F --> G
    V[CSV reconciliation · conditional denominators · release checks] -.-> B
    V -.-> D
    V -.-> G
```

</details>

| Layer | Engineering approach |
|:--|:--|
| **Source** | One 129,880 × 24 passenger survey CSV; original field names retained in the source. |
| **Preparation** | Parameterized `DataRoot` in Power Query; typed fields and explicit handling of missing arrival delay. |
| **Semantics** | Five tables: `Passengers`, `Services`, `Journey`, `DelayBands`, `MixGroups`; metadata maintained as **TMDL**. Helper tables support controlled comparisons, including disconnected analysis dimensions. |
| **Calculation** | **DAX** for selection-aware denominators, cabin/service comparisons, delay bands, paired records, absent groups and zero-rating sensitivity. The V5-E source declares **235 measures**; declaration count is not a claim of independent runtime testing of every measure. |
| **Visualization** | **Deneb/Vega** for bespoke compositions including the Service Intelligence Atlas and mirrored delay severity. Specs are embedded in the PBIR visual definitions and react to report context. |
| **Delivery** | **PBIP + PBIR** source format: report pages and semantic model are individually inspectable rather than trapped in a presentation image. |

<details>
<summary><strong>Implementation details, validation and denominator rules</strong></summary>

For source-specific notes, see [methodology](docs/methodology.md), [technical implementation](docs/technical-implementation.md) and [quality/release history](docs/release-notes.md). The analysis distinguishes all survey records, known-arrival observations, paired-delay records and per-attribute rating denominators. Missing values are not converted into zero. For service scores, zero/unavailable ratings are excluded by the 1–5 primary method and explicitly reconsidered in a separate sensitivity measure.

A visual selection should change the *interpretation or inspected attribute* without silently changing the respondent population where that would be analytically invalid. Unavailable comparison groups return unavailable values instead of a fabricated zero gap. Dashboard illustrations never substitute for source evidence.

</details>

## What the data cannot establish

- **No validated causal intervention effects.** Satisfaction, cabins, services and delay groups are observational associations.
- **No airline financial or operational outcomes.** The source provides neither verified revenue nor intervention cost, route, airline identity, flight chronology or controlled experiments.
- **No complete journey timeline.** Stage labels represent *groups of survey attributes*, not tracked chronological events.
- **Unknowns remain unknown.** In particular, 393 missing arrival delays remain excluded from known-arrival and paired comparisons.
- **Survey provenance and licensing require care.** The input is credited to an upstream public repository, but that repository does not provide an explicit `LICENSE` file as of this publication preparation. Public availability is not the same as redistribution permission. **The original CSV is deliberately not included here.**
- **Creative assets are illustrative.** AERIS is a fictional airline brand; staged cabin/aircraft artwork does not depict an actual operator or respondent.

## Opening the studio

> **Requirements:** Windows, a compatible Power BI Desktop release with Power BI Project (`.pbip`) support, and a Deneb custom visual installation permitted by the local Power BI environment. No paid Power BI Service deployment is required to inspect the project locally.

1. Obtain the source CSV from [the attributed original repository](https://github.com/tvishabhatt/Airline_Passenger_Analytics) under permissions applicable to your own use. Place it outside this public repository in your local dataset directory, or follow the private-release instructions if the project was distributed with permission.
2. Obtain the **final corrected AERIS PBIP source** from the project author, or place the approved release files in `project/AERIS.pbip`, `project/AERIS.Report/` and `project/AERIS.SemanticModel/` if that source has been added to this repository.
3. Open `AERIS.pbip`. In **Transform data → Edit parameters**, set `DataRoot` to the local folder expected by the Power Query source expression, then Apply and Refresh. A project-local absolute path from the author's machine is not portable.
4. Confirm the project loads with **129,880** unfiltered survey records and the six report pages. Review the methodology before interpreting service zeros or missing arrival delays.

**Reproducibility boundary:** This repository's documentation and screenshots can be read without Power BI Desktop. The PBIP model is reproducible only when the final corrected PBIP source and legitimately obtained CSV are present. See [repository publication guide](PUBLICATION_GUIDE.md) for the exact source-copy boundary.

## Source, release and repository

| Document | Why it exists |
|:--|:--|
| [Methodology and reconciliation](docs/methodology.md) | Column semantics, cohort rules, denominators and independent CSV checks |
| [Technical implementation](docs/technical-implementation.md) | PBIP/PBIR/TMDL, Deneb/Vega, measure organisation and interaction architecture |
| [Data attribution and licensing](docs/data-and-licensing.md) | Upstream source, redistribution policy and artwork provenance |
| [Release notes](docs/release-notes.md) | Development freeze, protected Page 01 revision, Page 03/05 fixes, audit limits |
| [Screenshot provenance](docs/screenshot-provenance.md) | Exact origins and handling of six real Desktop captures |
| [Publication guide](PUBLICATION_GUIDE.md) | How to assemble a public repo from the **current** Windows project without reverting hotfixes |

## The researcher

<table><tr><td width="84"><img src="assets/brand/aeris-mark.svg" alt="AERIS mark" width="84"></td><td>
<strong>Anandhu Suresh</strong><br>
Data Analytics · Business Intelligence · Analytical Research<br>
Independent projects designed around original questions, transparent evidence and inspectable analytical interfaces.<br><br>
<a href="https://anandhusuresh.vercel.app/">Portfolio</a> &nbsp;·&nbsp;
<a href="https://github.com/anandhusuresh04">GitHub</a> &nbsp;·&nbsp;
<a href="https://www.linkedin.com/in/anandhu-suresh-in/">LinkedIn</a>
</td></tr></table>

Interested in evidence-centred BI, analytics research or analytically rigorous visual products? Connect through [LinkedIn](https://www.linkedin.com/in/anandhu-suresh-in/).

<sub>© 2026 Anandhu Suresh, AERIS original documentation and presentation assets. Original survey and third-party material retain their respective ownership; see <a href="docs/data-and-licensing.md">licensing notes</a>. No licence is implied for the original dataset.</sub>
