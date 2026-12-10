# EF Reference Package Change Log

_All entries reflect commits that touch the `EF-Reference-Package` directory._

## 2026-12-10
- Corrected the global (`<location/>`) `Water use` (`b2ad66ce`) characterization factor for `Water, Emissions to water, unspecified` (`a3876d9b`) from `-4.2955E+01` to `-4.2950E+01` to restore 210/210 regional Input/Output magnitude symmetry.
- Renamed `lciamethods/9ec743ea-6b00-400d-a53b-61547a3fc03c.xml` to `lciamethods/503699e0-eca9-4089-8bf8-e0f49c93e578.xml` so all 25 LCIA method filenames match their internal `<common:UUID>`.
- Fixed the remaining 29th energy flow (`flows/cfbab3f5-0553-4a4d-baf0-8592d9866ab5.xml`, `Oil sand (10% bitumen)`) whose `Net calorific value` (`93a60a56-...-9a66`) `shortDescription` was still mislabeled as `Radioactivity` (completing PR #6).
- Fixed LCIA method metadata regressions from PR #4/#5: changed `fd530f00` Chinese `<common:name>` language attribute from `xml:lang="en"` to `xml:lang="zh"`, and normalized underscores to hyphens in `8c3141e9` (`Human toxicity, non-cancer-organics`) and `9d1d43a2` (`Human toxicity, non-cancer-inorganics`).
- Added verified single-compartment and carbon-origin missing characterization factors: `Methyl bromide` (`b5e3438d`, lower stratosphere, `0.57`) in `Ozone depletion` (`b5c629d6`), `2-methylbutan-1-ol` (`079c74c7`, lower stratosphere, `0.826`) and 10 outdoor air `carbon monoxide (biogenic)` / `carbon monoxide (land use change)` flows (`0.0456`, matching `carbon monoxide (fossil)` and `methane` multi-origin parity) in `Photochemical ozone formation, human health` (`b5c610fe`).

## 2025-11-13
- Standardised the `shortDescription` for 28 energy-related flow XMLs from "Radioactivity" to "Net calorific value" to match the property that is actually expressed.
- Updated `EF-Reference-Package/ILCD/lciamethods/b2ad6110-c78d-11e6-9d9d-cec0c932ce01.xml` so the impact method metadata stays aligned with the renamed flow property.

## 2025-09-19
- Normalised four LCIA method names (files `01500b74…`, `9ec743ea…`, `dacd48b5…`, `fd530f00…`) to follow the current naming convention, preventing duplicate or ambiguous labels in downstream tooling.

## 2025-09-02
- Added the missing Chinese translation string for 25 LCIA method definitions so bilingual UIs can render the "impact category" label consistently.

## 2025-06-06
- Reassigned the emissions category metadata for four elementary flows (carbon, phosphorus, silicon and oil) so they map to the correct impact pathway in EF calculations.

## 2024-09-29
- Initial import of the EF Reference Package datasets, including the complete ILCD flows, flow properties, categories, documents and supporting references.
