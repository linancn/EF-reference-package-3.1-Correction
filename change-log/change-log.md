# EF Reference Package Change Log

_All entries reflect commits that touch the `EF-Reference-Package` directory._

## 2026-12-12
- Purged remaining cross-CAS dirty `<common:synonyms>` collisions and 22+ whole-block foreign-substance synonym contaminations (`EF-14`) across 3,060 flows (17,284 dirty English tokens + 444 dirty non-English synonym tags across 180 flows, including `cumene → fenthion`, `ethanol`/`trans-1,2-dichloroethylene → arsenic`, `isopropanol → citric acid`, `4-pyridylamine → nickel`, `turpentine → acetone`, `benzidine → 1,4-dichlorobenzene`, `toxaphene → chlordane`, `cyclohexanol → phenol`, `quinoline → aldicarb`, `fluorine → HF`, `phosphine ↔ phosphorus`, `sulfur ↔ H₂S`, `arsenic ↔ arsine`, `hydramethylnon → cinnamaldehyde`, `DL-ethionine → busulfan`, `HFC-236cb → HFC-4310mee`, `3-methylhexane → 3-hexanone`, `crude oil → benzene`, `borax → 4-octylbenzoic acid`, and `nepheline → aluminum/silicic acid/sodium`), while explicitly preserving 30 verified legitimate/alternate-CAS synonym pairs (`0` unwhitelisted cross-CAS collisions remaining).
- Disambiguated all 6 remaining stereoisomer/mixture multi-CAS `<baseName>` pairs (`EF-13`, 91 flows: `81-13-0` `(2r)-` dexpanthenol, `4511-42-6` `(3s,6s)-` L-lactide, `141-02-6` `bis(2-ethylhexyl) fumarate` vs `142-16-5` `bis(2-ethylhexyl) maleate`, `17392-83-5`/`27871-49-4` `methyl (2r)/(2s)-2-hydroxypropanoate`, `7782-42-5` `carbon (graphite)`, `81412-43-3` `tridemorph (technical mixture)`), leaving `0` multi-CAS identical `<baseName>` collisions, and synchronized 284 referencing `<common:shortDescription>` entries across 4 LCIA method XMLs (zero CF numeric changes).
- Completed verified missing `<CASNumber>` tags on all 11 remaining non-CC monomer families (`EF-15`, 76 flows: `(Z)-HFC-1336` `692-49-9`, `Carbon tetrachloride` `56-23-5`, `HFC-1132a` `75-38-7`, `HFC-1141` `75-02-5`, `HFC-1234yf` `754-12-1`, `Methyl bromide` `74-83-9`, `Methylene chloride` `75-09-2`, `PFC-1114` `116-14-3`, `PFC-116` `76-16-4`, `PFC-1216` `116-15-4`, `perfluoro-2-methyl-3-pentanone` `756-13-8`).
- Added machine-readable duplicate flow UUID governance registry (`EF-16`: `docs/duplicate-flow-governance.md` and `docs/duplicate-flow-aliases.json`) documenting all 81 remaining `(baseName, compartment)` multi-UUID groups and 358 same-`(CAS, compartment)` groups with 196 CF-conflict-free 1-hop canonical aliases and zero deleted pinned UUIDs.

## 2026-12-10
- Cleaned severe cross-substance `<common:synonyms>` contamination across 25 carbon/methane flows (`EF-02`), 65 flows across 5 emission families (`sodium pentachlorophenolate`, `sulfur oxides`, `hydrocarbons, c3-4`, `1,2-dichlorobenzene`, `distillates (petroleum), hydrotreated light`), and 37 `carbon dioxide` flows (`Makr` typo); corrected `gypsum` (`08a91e70-...-97f8`) CAS from anhydrite `7778-18-9` to gypsum `13397-24-5` and removed anhydrite synonyms.
- Added verified missing `<CASNumber>` tags on 29 GHG flows (`PFC-318` `115-25-3`, `PFC-218` `76-19-7`, `PFC-31-10` `355-25-9`, `PFC-41-12` `678-26-2`, `PFC-51-14` `355-42-0`, `Methyl chloroform` `71-55-6`, `HFE-216` `1187-93-5`) and fixed PDF line-break hyphenation/bracket typos across 20 GHG `<baseName>` entries.
- Removed the erroneous `N2` CAS (`7727-37-9`) from all 5 `Nitrogen, organic bound` water emission flows.
- Corrected misnamed `<baseName>` entries across 65 flows: 13 `CAS 96-33-3` flows (`methacrylate` → `methyl acrylate`), 12 `CAS 8004-87-3` flows (`basic violet 2..13` → `basic violet 1` Excel autofill bug), and 4 unambiguous multi-CAS collision groups (`CAS 541-69-5` → `1,3-benzenediamine dihydrochloride`, `CAS 25377-72-4` → `pentene`, `CAS 7757-93-9` → `calcium hydrogen phosphate`, `CAS 9003-29-6` `76687408` → `butene, homopolymer (products derived from butene)`), and synchronized 224 referencing `<common:shortDescription>` entries across 10 LCIA method XMLs (zero CF numeric changes).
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
