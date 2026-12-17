# Methodology & numerical reconciliation

## Research frame

AERIS is a cross-sectional analysis of a passenger-satisfaction CSV with **129,880 rows and 24 columns**. The dataset includes respondent attributes, class and purpose, service ratings, departure and arrival delay, and a binary satisfaction label. It does **not** include a chronology of interventions, airline financials, routes or flights as independently verified operational objects.

## Data preparation principles

1. Preserve the raw survey and source attribution outside the public repo; never silently fill missing values.
2. Use `DataRoot` to parameterize the local CSV path in Power Query. Type columns deliberately; preserve source-compatible categorical spellings.
3. Keep `Arrival Delay` missingness separate from recorded zero delay. The source contains 393 missing arrival-delay records.
4. Define the main service rating on the 1–5 scale. A zero/unavailable response is not a satisfaction rating of zero; provide a separate zero-inclusive sensitivity comparison rather than replacing the primary definition.
5. Never average subgroup percentages without considering their underlying counts. Compare cohorts using matched definitions.
6. For difference measures, retain unrounded numeric precision until formatting. Difference in **pp** applies to satisfaction percentages; difference in **pts** applies to 1–5 ratings.
7. Preserve missing comparison-group states as unavailable; do not treat empty denominators as zero satisfaction.

## Unfiltered source reconciliation

| Claim | Calculation / denominator | Verified value |
|:--|:--|--:|
| Records | Count all source rows | 129,880 |
| Satisfied | `Satisfaction == 'Satisfied'` | 56,428 |
| Neutral/dissatisfied | Other recorded satisfaction outcome | 73,452 |
| Satisfaction rate | 56,428 / 129,880 | 43.45% |
| Known arrival delays | Non-null `Arrival Delay` | 129,487 |
| Missing arrival delays | Null `Arrival Delay` | 393 |
| Mean arrival delay | Mean across 129,487 known arrivals | 15.09 min |
| Mean primary 1–5 service rating | Mean of all valid 1–5 service attribute responses (pooled) | ≈3.28/5 |
| Economy class satisfaction | 10,943 satisfied / 58,309 | 18.77% |
| Business class satisfaction | 43,166 satisfied / 62,160 | 69.44% |
| Cabin gap within business-purpose travel | Business 72.04% – Economy 29.95% | +42.1 pp |
| Cabin gap within personal travel | Business 11.71% – Economy 10.20% | +1.5 pp |
| Wi-Fi mean | Positive ratings, unfiltered | 2.81/5 |
| Online boarding gap | Mean among satisfied – mean among other respondents | +1.45 pts |
| Initially delayed paired population | Departure delay positive and arrival known | 56,278 |
| Reduction among initially delayed pairs | 37,409 / 56,278 | 66.5% |
| Returning Economy unfavourable | Records in cohort with non-satisfied outcome | 35,697 |
| Returning Economy share of all unfavourable | 35,697 / 73,452 | 48.6% |

**Reporting scope:** Static values above are independently checked against the source CSV and align with documented unfiltered scenarios. They are not assertions that every DAX measure has been exercised in Power BI Desktop under all possible slicer combinations.

## Delay definitions

Arrival bands are 0, 1–15, 16–30, 31–60 and 61+ minutes. Their counts are 72,753; 27,176; 11,183; 9,287; and 9,088, totaling 129,487 known arrivals. Departure delay includes all 129,880 records. A paired comparison excludes missing arrival delay: 37,409 reduced, 61,058 unchanged (including zero-to-zero), and 31,020 increased, totaling 129,487.

## Interpretation boundaries

- Associations are not causal estimates; a +1.45 rating gap does not become a projected 1.45-point uplift.
- Service-stage averages group questionnaire attributes; they are not tracked events.
- A small cohort with a high unfavourable rate and a large cohort with a lower rate pose different investigative questions.
- No cost, revenue, retention, NPS, route or intervention metrics are estimated where the source cannot support them.
