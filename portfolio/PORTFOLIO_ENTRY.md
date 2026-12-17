# Portfolio integration — AERIS

**Project title:** AERIS — Airline Passenger Intelligence

**Eyebrow:** Passenger experience / Business Intelligence

**Short description (card):** Six connected Power BI investigations uncover how cabin, travel purpose, service ratings and flight delays shape observed passenger satisfaction—without confusing correlation with impact.

**Long description:** AERIS is an original, research-led airline intelligence studio built across six Power BI pages. Using 129,880 public survey records, the project combines Power Query preparation, a five-table TMDL semantic model, selection-aware DAX and Deneb/Vega visual engineering. It investigates passenger segmentation, fourteen service attributes, grouped service stages, paired arrival/departure delays and evidence-led research priorities. Its decision boundaries explicitly separate observations from causal claims and retain missingness, changing denominators and cohort-size uncertainty.

**Highlights:** `129,880 survey records` · `6 analytical chapters` · `14 service attributes` · `235 DAX measures declared`

**Tech stack:** Power BI Desktop · Power Query · DAX · Deneb · Vega · PBIP · PBIR · TMDL · Data validation

**Representative finding:** Returning Economy passengers contribute 35,697 of the 73,452 neutral/dissatisfied records (48.6%). A high-volume cohort and a high-rate cohort are not necessarily the same investigative priority.

**Research question:** How does the view of passenger dissatisfaction change when we disaggregate by cohort, service attributes and delay experience?

**Limitations:** Survey associations are not causal intervention effects. No verified airline identity, revenue, routes, flight-level history or cost data.

**Project URL (after repo creation):** https://github.com/anandhusuresh04/aeris-airline-passenger-intelligence

**Portfolio image:** `assets/screenshots/01-executive-overview.png` (actual Desktop screenshot), or `assets/brand/aeris-cinematic-hero.jpg` for a cinematic cover (illustrative, not dashboard evidence).

## Existing portfolio mapping

Your React/Vite portfolio repository uses `src/projects.js` with objects created by `p(id,title,domain,subtitle,summary,metrics,stack,extra)`; add the entry below to `window.PROJECTS`, with category and image mapping resolved according to current UI infrastructure:

```javascript
p('aeris','AERIS Airline Passenger Intelligence','Business intelligence','Passenger experience intelligence','Six connected Power BI investigations of cohort-sensitive passenger satisfaction, service quality and delay exposure.',[['129,880','Survey records'],['6','Report chapters'],['14','Service attributes']],['Power BI','Power Query','DAX','Deneb','Vega','PBIR','TMDL'],{repo:github+'aeris-airline-passenger-intelligence',featured:true,art:'travel',finding:'Returning Economy accounts for 35,697 of 73,452 neutral/dissatisfied records (48.6%). Exposure and unfavourable rates identify different research priorities.',question:'How does apparent passenger dissatisfaction change when we condition on the cabin, purpose and service experience?',method:'Independent source reconciliation, five-table TMDL model, 235 DAX measure declarations, six PBIR report pages and custom Vega visualizations.',limit:'Observational survey, not a causally identified intervention model; no revenue, airline identity or route-level operational claims.'}),
```

The portfolio's image mapping may require a corresponding `project-aeris` entry and an actual screenshot file. Do not replace the site's hero or other existing project cards.
