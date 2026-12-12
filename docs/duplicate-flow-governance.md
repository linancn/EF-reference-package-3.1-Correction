# EF 3.1 Duplicate Flow UUID Governance Registry (`EF-16`)

## Policy: Preserve Pinned Flow UUIDs

Downstream LCI databases, mapping tables, and published datasets pin EF 3.1 elementary flow UUIDs directly. Therefore, duplicate flow XML files are **never deleted silently** from `EF-Reference-Package/ILCD/flows/`.

Instead, this repository publishes a single machine-readable alias registry — [`docs/duplicate-flow-aliases.json`](./duplicate-flow-aliases.json) — so downstream importers, mappers, and solvers can deterministically resolve duplicate/deprecated UUIDs to one canonical UUID without breaking existing pinned references.

### Canonical Selection & Safety Rules

For every multi-UUID group, the recommended `canonical_uuid` is selected deterministically by:

1. Characterized flow (`has_cf = true`) over zero-CF flow.
2. Higher LCIA method coverage (`cf_method_count`).
3. Presence of a verified `<CASNumber>`.
4. Core ILCD UUID prefix (`08a91e70-*` / `fe0acd60-*`) when otherwise tied.
5. Higher `<common:dataSetVersion>`.
6. Lexicographically smallest UUID as final deterministic tie-breaker.

**CF-Conflict Safety Guard:** Any multi-UUID group whose members carry **divergent numeric characterization factors** (relative difference > 1% on a shared method, or mutually exclusive non-zero LCIA methods) or **different reference flow properties** (e.g., Mass vs. Radioactivity) is explicitly flagged `pending_track_a_cf_reconciliation` or `keep_distinct` and is **excluded** from `flat_alias_map` until Track A (`#9` `EF-12` / `EF-03`) reconciles primary-source CFs.

---

## Corpus Progression Summary

| Stage | Case-insensitive `(baseName, compartment)` multi-UUID groups | Notes |
| --- | ---: | --- |
| Pre-PR #8 baseline | 184 | Included `EF-11` (`Basic Violet`) and 4 `EF-13` misnamed multi-CAS groups |
| Post-PR #8 (`main` `6a114a8fe`) | 146 | 38 multi-CAS groups resolved in PR #8 |
| Post-`EF-13` (this PR) | **81** | All 64 remaining multi-CAS stereoisomer/mixture pairs disambiguated (`0` multi-CAS identical `baseName` collisions remain) |

### Remaining `(baseName, compartment)` Multi-UUID Groups by Category

| Category | Groups | Safe auto-alias (`alias_to_canonical`) | Pending Track A / Distinct |
| --- | ---: | ---: | ---: |
| `both_characterized` | 53 | 20 | 33 |
| `both_zero_cf` | 16 | 16 | 0 |
| `cas_vs_no_cas` | 3 | 3 | 0 |
| `case_only_diff` | 6 | 6 | 0 |
| `characterized_vs_zero_cf` | 3 | 3 | 0 |

Total safe O(1) UUID alias mappings in `flat_alias_map`: **196** (covering both `(baseName, compartment)` duplicates and CF-compatible same-`(CAS, compartment)` monomer aliases).

---

## Priority Highlighted Cases (Issue #9 `EF-15` / `EF-16`)

### 1. PR #3 Soil Category Migration Zero-CF Collisions (`characterized_vs_zero_cf` — 3 groups)

PR #3 migrated 4 soil flows into `Emissions to non-agricultural soil`, creating 3 zero-CF duplicates that collide in exact `(baseName, compartment)` with existing characterized flows:

| `baseName` | Compartment | Deprecated zero-CF UUID | Recommended Canonical UUID | Canonical LCIA Methods |
| --- | --- | --- | --- | ---: |
| `Oils, unspecified` | Emissions / Emissions to soil / Emissions to non-agricultural soil | `8d467a31-5ee4-4890-83ea-d7d191034dfc` (0 methods) | `f3a46e24-de9e-4796-be40-eb4221021334` | 4 |
| `Phosphorus` | Emissions / Emissions to soil / Emissions to non-agricultural soil | `84ae695d-4e87-4e02-9152-261516d4975d` (0 methods) | `63bdc31c-8ddf-4b10-bbe1-e27b57b9858b` | 5 |
| `Silicon` | Emissions / Emissions to soil / Emissions to non-agricultural soil | `7bd57a67-e05a-426a-9b97-16638d41fad9` (0 methods) | `a6ac16db-de27-4dae-86f2-26ceeaeb582d` | 4 |

### 2. Exact Duplicate & Case-Only Duplicate Highlights

- **`Nitrogen, organic bound`** (`Emissions to fresh water`): `1afb7a07-9997-41c4-be86-0477510b1593` (canonical) ↔ `d34249fd-57f6-4475-9d8a-7484f2237c1f` (alias). Both are zero-CF after PR #8 removed the erroneous N₂ CAS `7727-37-9`.
- **`Carbon dioxide (fossil)`** (`Renewable material resources from air`): `726a7406-31b5-4a47-9637-9a4a127f2a88` (canonical) ↔ `e99843b7-3d1d-4d62-b570-c61a7bc84f60` (alias). Case-only `baseName` difference with identical CFs.
- **`3,3,4,4,5,5,6,6,6-nonafluorohex-1-ene`** (`CAS 19430-93-4`, 4 air compartments): case-only duplicates with identical CFs.

### 3. `EF-15` Same-CAS Monomer Alias Families (e.g., `Methylene chloride` 3-Way Split)

After adding verified `<CASNumber>` tags to all 11 remaining non-CC monomer families (76 flows) in `EF-15`, each trivial-name monomer flow is now deterministically linked by CAS to its canonical EF 3.1 IUPAC/core companion:

| Monomer Family | Verified CAS | Compartments with Same-CAS Multi-UUID | Classification |
| --- | --- | ---: | --- |
| `pfc-1114`, `tetrafluoroethylene` | `116-14-3` | 4 | `synonym_baseName_duplicate_same_cas` |
| `1,1,2,3,3,3-hexafluoroprop-1-ene`, `pfc-1216` | `116-15-4` | 4 | `synonym_baseName_duplicate_same_cas` |
| `1,1,2-trifluoro-2-(trifluoromethoxy)ethene`, `hfe-216` | `1187-93-5` | 5 | `synonym_baseName_duplicate_same_cas` |
| `carbon tetrachloride`, `cfc-10` | `56-23-5` | 5 | `synonym_baseName_duplicate_same_cas` |
| `(2z)-1,1,1,4,4,4-hexafluorobut-2-ene`, `(z)-hfc-1336` | `692-49-9` | 5 | `synonym_baseName_duplicate_same_cas` |
| `halon-1001`, `methyl bromide` | `74-83-9` | 13 | `synonym_baseName_duplicate_same_cas` |
| `fluoroethylene`, `hfc-1141` | `75-02-5` | 5 | `synonym_baseName_duplicate_same_cas` |
| `dichloromethane`, `methylene chloride` | `75-09-2` | 13 | `synonym_baseName_duplicate_same_cas` |
| `1,1-difluoroethene`, `hfc-1132a` | `75-38-7` | 5 | `synonym_baseName_duplicate_same_cas` |
| `hfc-1234yf`, `polyhaloalkene` | `754-12-1` | 5 | `synonym_baseName_duplicate_same_cas` |
| `1,1,1,2,2,4,5,5,5-nonafluoro-4-(trifluoromethyl )-3-pentanone`, `perfluoro-2-methyl-3-pentanone` | `756-13-8` | 4 | `synonym_baseName_duplicate_same_cas` |
| `hfc-116`, `pfc-116` | `76-16-4` | 4 | `synonym_baseName_duplicate_same_cas` |

### 4. Same-`(CAS, compartment)` Groups Breakdown

| Classification | Groups | Status |
| --- | ---: | --- |
| `different_reference_flow_property` | 2 | `keep_distinct` |
| `intentional_origin_or_form_distinction` | 68 | `keep_distinct` |
| `synonym_baseName_duplicate_same_cas` | 146 | `alias_to_canonical` |
| `track_a_hfe_isomer_cas_collision` | 45 | `pending_track_a_cf_reconciliation` |
| `track_a_split_ec_or_cf_divergence` | 97 | `pending_track_a_cf_reconciliation` |

---

## Complete `(baseName, compartment)` Multi-UUID Table (All 82 Groups)

| Group | `baseName` | Compartment | Category | Status | Canonical UUID | Alias UUID(s) |
| --- | --- | --- | --- | --- | --- | --- |
| BN-001 | `1,6-hexanediyl-bis(2-(2-(1-ethylpentyl)-3-oxazolidinyl)ethyl)carbamate` | Emissions / Emissions to air / Emissions to air, indoor | `both_characterized` | `pending_track_a_cf_reconciliation` | `fe326cbf-1031-46f7-96d1-8b061edc46e1` | `afb4ca5d-fb90-4a01-9741-335722f212e3` |
| BN-002 | `1,6-hexanediyl-bis(2-(2-(1-ethylpentyl)-3-oxazolidinyl)ethyl)carbamate` | Emissions / Emissions to air / Emissions to air, unspecified | `both_characterized` | `pending_track_a_cf_reconciliation` | `ec44e84f-47a4-4c87-9a2d-989fc5a76ff1` | `84482e6b-7a07-49b3-86be-5200148d0b2f` |
| BN-003 | `1,6-hexanediyl-bis(2-(2-(1-ethylpentyl)-3-oxazolidinyl)ethyl)carbamate` | Emissions / Emissions to air / Emissions to air, unspecified (long-term) | `both_characterized` | `pending_track_a_cf_reconciliation` | `5091a520-b654-4d99-83c3-996abd742561` | `8c5f6ff1-1729-4f14-a5b0-c4aa1a8a2b09` |
| BN-004 | `1,6-hexanediyl-bis(2-(2-(1-ethylpentyl)-3-oxazolidinyl)ethyl)carbamate` | Emissions / Emissions to air / Emissions to lower stratosphere and upper troposphere | `both_characterized` | `pending_track_a_cf_reconciliation` | `846e8ce4-3bc2-469f-be64-cd900528f69d` | `a52dcdf2-4ab9-4729-9a79-2049d58eddce` |
| BN-005 | `1,6-hexanediyl-bis(2-(2-(1-ethylpentyl)-3-oxazolidinyl)ethyl)carbamate` | Emissions / Emissions to air / Emissions to non-urban air or from high stacks | `both_characterized` | `pending_track_a_cf_reconciliation` | `2667d324-edee-4602-bd77-0bb780a213d5` | `4d72a9ea-f1be-49bc-87be-3c3038f6cc53` |
| BN-006 | `1,6-hexanediyl-bis(2-(2-(1-ethylpentyl)-3-oxazolidinyl)ethyl)carbamate` | Emissions / Emissions to air / Emissions to urban air close to ground | `both_characterized` | `pending_track_a_cf_reconciliation` | `b0c3d94c-a4c5-4416-b804-a05b99f12ad1` | `26f8ee6e-638a-487c-bd7c-9d2c13ee359c` |
| BN-007 | `1,6-hexanediyl-bis(2-(2-(1-ethylpentyl)-3-oxazolidinyl)ethyl)carbamate` | Emissions / Emissions to soil / Emissions to agricultural soil | `both_characterized` | `pending_track_a_cf_reconciliation` | `6c7e860b-c5b4-4cae-b5d8-fc204aef3e8f` | `b2e35b7b-decc-4f54-8093-c78e70ba49ab` |
| BN-008 | `1,6-hexanediyl-bis(2-(2-(1-ethylpentyl)-3-oxazolidinyl)ethyl)carbamate` | Emissions / Emissions to soil / Emissions to non-agricultural soil | `both_characterized` | `pending_track_a_cf_reconciliation` | `ea712464-aef6-4ca3-bf36-09cff4936001` | `be9b22ef-cd83-47e9-bf7e-87be9d654a22` |
| BN-009 | `1,6-hexanediyl-bis(2-(2-(1-ethylpentyl)-3-oxazolidinyl)ethyl)carbamate` | Emissions / Emissions to soil / Emissions to soil, unspecified | `both_characterized` | `pending_track_a_cf_reconciliation` | `88366854-c17e-4b58-99e7-caa296d34eb4` | `cfd6f035-fd08-4422-9e95-4bcafdabdabb` |
| BN-010 | `1,6-hexanediyl-bis(2-(2-(1-ethylpentyl)-3-oxazolidinyl)ethyl)carbamate` | Emissions / Emissions to water / Emissions to fresh water | `both_characterized` | `pending_track_a_cf_reconciliation` | `0609994c-648e-4dbb-aedd-3cb1957aed0a` | `521e9528-4e5b-4cb6-b776-8472317379d4` |
| BN-011 | `1,6-hexanediyl-bis(2-(2-(1-ethylpentyl)-3-oxazolidinyl)ethyl)carbamate` | Emissions / Emissions to water / Emissions to sea water | `both_characterized` | `pending_track_a_cf_reconciliation` | `e4c2448a-8026-481e-a3a9-b1841896ac0f` | `d5b364f7-cb90-4394-a20c-9681eafec2e2` |
| BN-012 | `1,6-hexanediyl-bis(2-(2-(1-ethylpentyl)-3-oxazolidinyl)ethyl)carbamate` | Emissions / Emissions to water / Emissions to water, unspecified | `both_characterized` | `pending_track_a_cf_reconciliation` | `df86d1d3-8b80-4aa7-acc1-820c1f29fd79` | `37033cae-1903-40cd-98a0-379b4dfd032e` |
| BN-013 | `1,6-hexanediyl-bis(2-(2-(1-ethylpentyl)-3-oxazolidinyl)ethyl)carbamate` | Emissions / Emissions to water / Emissions to water, unspecified (long-term) | `both_characterized` | `pending_track_a_cf_reconciliation` | `5fde457a-9cd0-4d6d-a720-e0c34b7f0148` | `d567f8ba-1f02-4027-9072-077fb51e751c` |
| BN-014 | `3,3,4,4,5,5,6,6,6-nonafluorohex-1-ene` | Emissions / Emissions to air / Emissions to air, unspecified | `case_only_diff` | `alias_to_canonical` | `8a30f150-e251-11e6-bf01-fe55135034f3` | `50d9c693-a958-4d22-9655-369daf32aa77` |
| BN-015 | `3,3,4,4,5,5,6,6,6-nonafluorohex-1-ene` | Emissions / Emissions to air / Emissions to air, unspecified (long-term) | `case_only_diff` | `alias_to_canonical` | `8a30f90c-e251-11e6-bf01-fe55135034f3` | `8270f3f0-e7b1-4347-a8e2-a072acdae8b6` |
| BN-016 | `3,3,4,4,5,5,6,6,6-nonafluorohex-1-ene` | Emissions / Emissions to air / Emissions to non-urban air or from high stacks | `case_only_diff` | `alias_to_canonical` | `8a30fb0a-e251-11e6-bf01-fe55135034f3` | `838cd23f-fed8-43a4-8e12-01e52975f599` |
| BN-017 | `3,3,4,4,5,5,6,6,6-nonafluorohex-1-ene` | Emissions / Emissions to air / Emissions to urban air close to ground | `case_only_diff` | `alias_to_canonical` | `8a30fcb8-e251-11e6-bf01-fe55135034f3` | `008c0e18-ba79-438f-b880-d77a903f54d3` |
| BN-018 | `acrylate, ion` | Emissions / Emissions to water / Emissions to fresh water | `both_characterized` | `alias_to_canonical` | `0eed1672-eb5d-4324-95f4-3ca787797e45` | `83e43d6e-e49f-45dc-aff1-edb87ce3bce8` |
| BN-019 | `borate` | Emissions / Emissions to water / Emissions to fresh water | `both_zero_cf` | `alias_to_canonical` | `cee65287-0c36-4da6-8734-b00759c1a272` | `dc2b1831-0f28-4e77-a305-ad2b0366cf1e` |
| BN-020 | `butene, homopolymer (products derived from butene)` | Emissions / Emissions to air / Emissions to air, indoor | `both_characterized` | `alias_to_canonical` | `1185a8ab-ace4-44bc-821f-3e5af4085063` | `76687408-858e-48d8-b122-ec7bf5bb752d` |
| BN-021 | `carbon` | Emissions / Emissions to soil / Emissions to non-agricultural soil | `both_zero_cf` | `alias_to_canonical` | `92ff12d8-9308-4723-b99a-f049ad0d3040` | `bc2fed3b-e802-46c1-8609-8798154bb9bd` |
| BN-022 | `carbon dioxide (fossil)` | Resources / Resources from air / Renewable material resources from air | `case_only_diff` | `alias_to_canonical` | `726a7406-294b-4da6-b772-5612b0be0014` | `e99843b7-e598-447a-ab73-d01f179f0f8c` |
| BN-023 | `curium alpha` | Emissions / Emissions to water / Emissions to fresh water | `both_zero_cf` | `alias_to_canonical` | `d4709b1e-9f03-4fdb-ac9e-c63f3ad07d54` | `f2c32777-28d6-421b-b669-27783a63cf84` |
| BN-024 | `dichromate` | Emissions / Emissions to water / Emissions to fresh water | `both_zero_cf` | `alias_to_canonical` | `5a630ec5-549b-458c-984c-f5f8faf7f638` | `f08d395e-6ef0-4ef0-af77-e40b9d5e5a07` |
| BN-025 | `diethyl ether` | Emissions / Emissions to air / Emissions to air, unspecified | `both_characterized` | `alias_to_canonical` | `fe0acd60-3ddc-11dd-a443-0050c2490048` | `68fe39e7-9bd5-4ae6-b161-2a5c9afab42c` |
| BN-026 | `diethyl ether` | Emissions / Emissions to air / Emissions to air, unspecified (long-term) | `both_characterized` | `alias_to_canonical` | `fe0acd60-3ddc-11dd-a444-0050c2490048` | `58f39988-5cc5-47b3-b7c3-d98fb1682d70` |
| BN-027 | `diethyl ether` | Emissions / Emissions to air / Emissions to lower stratosphere and upper troposphere | `both_characterized` | `alias_to_canonical` | `d86c88d3-6555-11dd-ad8b-0800200c9a66` | `13ad90ea-745e-4959-9fea-73c62d5054d2` |
| BN-028 | `diethyl ether` | Emissions / Emissions to air / Emissions to non-urban air or from high stacks | `both_characterized` | `alias_to_canonical` | `fe0acd60-3ddc-11dd-a446-0050c2490048` | `ac51181c-2353-48d4-bded-a77b18d227d8` |
| BN-029 | `diethyl ether` | Emissions / Emissions to air / Emissions to urban air close to ground | `both_characterized` | `alias_to_canonical` | `fe0acd60-3ddc-11dd-a445-0050c2490048` | `a523b478-c0d0-476f-8cd7-c489d654a24c` |
| BN-030 | `dissolved solids` | Emissions / Emissions to water / Emissions to fresh water | `both_zero_cf` | `alias_to_canonical` | `328c053e-62db-4d87-97c6-1a1cd2a44f6c` | `7badfc6e-2e4d-4e00-84cb-ba68363e7062` |
| BN-031 | `hydrocarbons, aliphatic, alkanes, unspecified` | Emissions / Emissions to water / Emissions to fresh water | `both_zero_cf` | `alias_to_canonical` | `2b0667fc-b99b-44c6-80d4-1b0611c29924` | `e45cf414-fc39-4ff9-9a29-ae666c6402e0` |
| BN-032 | `hydrocarbons, aliphatic, unsaturated` | Emissions / Emissions to water / Emissions to fresh water | `both_zero_cf` | `alias_to_canonical` | `40eeedc6-2887-4598-835d-46464ae5996f` | `daafc3d3-9ff0-4e24-a5fe-6f98bca1589c` |
| BN-033 | `kresoxim methyl` | Emissions / Emissions to air / Emissions to air, indoor | `both_characterized` | `pending_track_a_cf_reconciliation` | `1f12ecf7-0d12-448d-b2f5-f8548aab0ab2` | `aab5c4f2-c008-4316-a724-c19069915268` |
| BN-034 | `kresoxim methyl` | Emissions / Emissions to air / Emissions to air, unspecified | `both_characterized` | `pending_track_a_cf_reconciliation` | `4d9a8790-3ddd-11dd-95d2-0050c2490048` | `f6147e3a-867c-4f4f-970a-2d2ee8ec887c` |
| BN-035 | `kresoxim methyl` | Emissions / Emissions to air / Emissions to air, unspecified (long-term) | `both_characterized` | `pending_track_a_cf_reconciliation` | `4d9a8790-3ddd-11dd-95d3-0050c2490048` | `8db7392c-7b03-41aa-a4a0-c26a507fbc0f` |
| BN-036 | `kresoxim methyl` | Emissions / Emissions to air / Emissions to lower stratosphere and upper troposphere | `both_characterized` | `pending_track_a_cf_reconciliation` | `64b1f554-6556-11dd-ad8b-0800200c9a66` | `7d8f8de6-dd8c-4503-9749-a30c7c0986a0` |
| BN-037 | `kresoxim methyl` | Emissions / Emissions to air / Emissions to non-urban air or from high stacks | `both_characterized` | `pending_track_a_cf_reconciliation` | `4d9a8790-3ddd-11dd-95d5-0050c2490048` | `a2b877a7-c706-4dc4-ba4a-6a56c81db7a8` |
| BN-038 | `kresoxim methyl` | Emissions / Emissions to air / Emissions to urban air close to ground | `both_characterized` | `pending_track_a_cf_reconciliation` | `4d9a8790-3ddd-11dd-95d4-0050c2490048` | `35debb72-e172-4cac-ba3d-30fc1250ef80` |
| BN-039 | `kresoxim methyl` | Emissions / Emissions to soil / Emissions to agricultural soil | `both_characterized` | `pending_track_a_cf_reconciliation` | `08a91e70-3ddc-11dd-95c2-0050c2490048` | `8e374806-0927-45ba-bbd5-d31fa2f6cf0e` |
| BN-040 | `kresoxim methyl` | Emissions / Emissions to soil / Emissions to non-agricultural soil | `both_characterized` | `pending_track_a_cf_reconciliation` | `08a91e70-3ddc-11dd-95c7-0050c2490048` | `8924aa98-f3ce-43bb-8718-cc401f85153a` |
| BN-041 | `kresoxim methyl` | Emissions / Emissions to soil / Emissions to soil, unspecified | `both_characterized` | `pending_track_a_cf_reconciliation` | `08a91e70-3ddc-11dd-95c3-0050c2490048` | `9f508f9a-6ec3-4060-a411-91b67a88b7f4` |
| BN-042 | `kresoxim methyl` | Emissions / Emissions to water / Emissions to fresh water | `both_characterized` | `pending_track_a_cf_reconciliation` | `08a91e70-3ddc-11dd-95c4-0050c2490048` | `0e5a262d-948e-4a6b-8b48-53e7b29ffe06` |
| BN-043 | `kresoxim methyl` | Emissions / Emissions to water / Emissions to sea water | `both_characterized` | `pending_track_a_cf_reconciliation` | `08a91e70-3ddc-11dd-95c8-0050c2490048` | `6dabb931-ca96-4c5a-8ba9-7bcd79773d0d` |
| BN-044 | `kresoxim methyl` | Emissions / Emissions to water / Emissions to water, unspecified | `both_characterized` | `pending_track_a_cf_reconciliation` | `08a91e70-3ddc-11dd-95c6-0050c2490048` | `4fc59774-0157-4dda-9fae-e0e9cfdc7d4e` |
| BN-045 | `kresoxim methyl` | Emissions / Emissions to water / Emissions to water, unspecified (long-term) | `both_characterized` | `pending_track_a_cf_reconciliation` | `08a91e70-3ddc-11dd-95c5-0050c2490048` | `85c1b9b3-59e5-4154-983e-577825f661ed` |
| BN-046 | `lactic acid` | Emissions / Emissions to water / Emissions to fresh water | `both_characterized` | `alias_to_canonical` | `8fbbe8a1-da56-4184-9456-b7a5b88a7f68` | `bb0a6d7c-205c-4be3-a02d-60d97924e799` |
| BN-047 | `methylene chloride` | Emissions / Emissions to air / Emissions to air, indoor | `both_characterized` | `alias_to_canonical` | `01df88ac-099a-413d-9fce-752082d715d0` | `f92d55fb-6c4b-47eb-afb1-b449c64ba336` |
| BN-048 | `methylene chloride` | Emissions / Emissions to air / Emissions to lower stratosphere and upper troposphere | `both_characterized` | `alias_to_canonical` | `595b2c87-0c35-426b-8366-df73e101646e` | `d545148b-a5b9-42bb-af06-f54cb303e350` |
| BN-049 | `methylene chloride` | Emissions / Emissions to soil / Emissions to agricultural soil | `both_characterized` | `alias_to_canonical` | `bb241210-aaf1-4fff-b6bd-9b115ac11b6d` | `cc823d3e-7a18-41fe-b021-664035eac21d` |
| BN-050 | `methylene chloride` | Emissions / Emissions to soil / Emissions to non-agricultural soil | `both_characterized` | `alias_to_canonical` | `36c044bd-9a60-4473-82e6-555a94b753ed` | `f8de77f0-5ac0-4624-949f-50678c21b0d7` |
| BN-051 | `methylene chloride` | Emissions / Emissions to soil / Emissions to soil, unspecified | `both_characterized` | `alias_to_canonical` | `a35d01c1-3eb6-4fee-a37c-e62772a4b880` | `c4a99bb4-8fdc-4ee3-87d9-4907366aa6f3` |
| BN-052 | `methylene chloride` | Emissions / Emissions to water / Emissions to fresh water | `both_characterized` | `alias_to_canonical` | `90e2128b-1510-4a86-9800-df6fdb98a1fb` | `e6bf837f-8c72-4a68-b282-7f414354bf44` |
| BN-053 | `methylene chloride` | Emissions / Emissions to water / Emissions to sea water | `both_characterized` | `alias_to_canonical` | `717265dd-d96a-4e0e-a5ca-8d4ee106895c` | `9a4f1c3a-9891-43b7-a470-79d51a1729e9` |
| BN-054 | `methylene chloride` | Emissions / Emissions to water / Emissions to water, unspecified | `both_characterized` | `alias_to_canonical` | `086aceab-7365-4d5c-b9c8-cc81610a72fc` | `74f67533-19e0-4d6c-a36f-85d98f8b22d9` |
| BN-055 | `methylene chloride` | Emissions / Emissions to water / Emissions to water, unspecified (long-term) | `both_characterized` | `alias_to_canonical` | `0f5baea9-203e-4280-bb66-67da83840161` | `68b1f890-bccc-4c43-a591-e4909b1c5062` |
| BN-056 | `municipal solid waste deposition` | Wastes / Post consumer waste | `both_zero_cf` | `alias_to_canonical` | `4f19ca09-7b3b-11dd-ad8b-0800200c9a66` | `4f19ca0a-7b3b-11dd-ad8b-0800200c9a66`, `4f19ca0b-7b3b-11dd-ad8b-0800200c9a66`, `4f19ca0c-7b3b-11dd-ad8b-0800200c9a66` |
| BN-057 | `nitrogen, organic bound` | Emissions / Emissions to water / Emissions to fresh water | `both_zero_cf` | `alias_to_canonical` | `1afb7a07-3a0d-45e3-baa8-d3013042a976` | `d34249fd-de44-47e2-80f1-9c4fffad979d` |
| BN-058 | `noble gases, radioactive, unspecified` | Emissions / Emissions to air / Emissions to air, unspecified | `case_only_diff` | `alias_to_canonical` | `1e45f7d3-9755-4b86-8815-e15e3e01d8b3` | `469c8a5f-db2b-4e52-8d3d-ba9bedd52f6b` |
| BN-059 | `oils, unspecified` | Emissions / Emissions to soil / Emissions to non-agricultural soil | `characterized_vs_zero_cf` | `alias_to_canonical` | `f3a46e24-de9e-4796-be40-eb4221021334` | `8d467a31-5ee4-4890-83ea-d7d191034dfc` |
| BN-060 | `paraffins` | Emissions / Emissions to water / Emissions to fresh water | `both_characterized` | `alias_to_canonical` | `38bf1669-d5dc-4400-a608-fbde9f878b31` | `444a5342-144b-4c56-b5ae-21cf132dddcf` |
| BN-061 | `particles (> pm10)` | Emissions / Emissions to air / Emissions to urban air high stack | `both_zero_cf` | `alias_to_canonical` | `21de207a-ee11-11e6-bc64-92361f002671` | `9fbb2314-ed5b-11e6-bc64-92361f002671` |
| BN-062 | `phosphorus` | Emissions / Emissions to soil / Emissions to non-agricultural soil | `characterized_vs_zero_cf` | `alias_to_canonical` | `63bdc31c-8ddf-4b10-bbe1-e27b57b9858b` | `84ae695d-4e87-4e02-9152-261516d4975d` |
| BN-063 | `phosphorus` | Emissions / Emissions to water / Emissions to fresh water | `both_characterized` | `alias_to_canonical` | `25d5cc35-2827-4541-9412-fa45c9313bbe` | `631b2cb3-35e6-4c01-ab28-9b49dbb115df` |
| BN-064 | `plutonium-alpha` | Emissions / Emissions to water / Emissions to fresh water | `both_zero_cf` | `alias_to_canonical` | `aef0887d-2891-4c4c-9e3f-7c17c0b63e8f` | `ee41dce3-5f96-426d-a7b2-e2aff991369d` |
| BN-065 | `radioactive species, alpha emitters` | Emissions / Emissions to water / Emissions to fresh water | `both_zero_cf` | `alias_to_canonical` | `6ef4b2ee-8f56-4b68-bbee-dfe809dc33b0` | `ac6fd525-e7b4-46fc-a613-5f2801c5c0ff` |
| BN-066 | `radioactive species, from fission and activation` | Emissions / Emissions to water / Emissions to fresh water | `both_zero_cf` | `alias_to_canonical` | `f82e79b9-6105-48b2-b6ab-71cae8d3c9fe` | `fefb5ea8-6099-4482-8be7-57440aa8b141` |
| BN-067 | `radioactive species, nuclides, unspecified` | Emissions / Emissions to water / Emissions to fresh water | `both_zero_cf` | `alias_to_canonical` | `323cfab2-1ce7-4dcd-8db8-fbe1fb76496c` | `6908966d-967d-4bd8-af21-7acb518eae62` |
| BN-068 | `radioactive tailings` | Wastes / Radioactive waste | `both_zero_cf` | `alias_to_canonical` | `85df041d-c945-4afe-a8d4-0d80e16c3786` | `91a30fcc-2aeb-496f-bdd6-a5f849c75e85` |
| BN-069 | `silicon` | Emissions / Emissions to soil / Emissions to non-agricultural soil | `characterized_vs_zero_cf` | `alias_to_canonical` | `a6ac16db-de27-4dae-86f2-26ceeaeb582d` | `7bd57a67-e05a-426a-9b97-16638d41fad9` |
| BN-070 | `silicon` | Emissions / Emissions to water / Emissions to fresh water | `both_characterized` | `alias_to_canonical` | `093bf3d4-d071-46e9-9b6d-065b1ec46643` | `ea1aba8a-bb55-44c3-9769-2e01e780b28a` |
| BN-071 | `technetium-99m` | Emissions / Emissions to water / Emissions to fresh water | `cas_vs_no_cas` | `alias_to_canonical` | `13e353a4-e56c-477b-abd0-4ede4def91ad` | `94b93899-b947-456b-8143-01d6fcbd7512` |
| BN-072 | `tellurium-123m` | Emissions / Emissions to water / Emissions to fresh water | `cas_vs_no_cas` | `alias_to_canonical` | `5f968663-40ef-4da4-ba31-47c7b1b600f1` | `db1d0ab4-2e87-4f48-aa3c-c543d2d23cd6` |
| BN-073 | `turpentine` | Emissions / Emissions to soil / Emissions to agricultural soil | `both_characterized` | `pending_track_a_cf_reconciliation` | `29061453-6556-11dd-ad8b-0800200c9a66` | `72a04c98-6939-4e89-a1a9-45878da175d7` |
| BN-074 | `turpentine` | Emissions / Emissions to soil / Emissions to non-agricultural soil | `both_characterized` | `pending_track_a_cf_reconciliation` | `29061456-6556-11dd-ad8b-0800200c9a66` | `aed51cd8-3073-4125-b07b-82d0a4905a51` |
| BN-075 | `turpentine` | Emissions / Emissions to soil / Emissions to soil, unspecified | `both_characterized` | `pending_track_a_cf_reconciliation` | `29061458-6556-11dd-ad8b-0800200c9a66` | `01bc88d7-b8a4-42c1-aa30-8fcd6b179387` |
| BN-076 | `turpentine` | Emissions / Emissions to water / Emissions to fresh water | `both_characterized` | `pending_track_a_cf_reconciliation` | `29061454-6556-11dd-ad8b-0800200c9a66` | `324f18e2-bbb5-428a-a9aa-f7f5b91b5f79` |
| BN-077 | `turpentine` | Emissions / Emissions to water / Emissions to sea water | `both_characterized` | `pending_track_a_cf_reconciliation` | `29061457-6556-11dd-ad8b-0800200c9a66` | `296f9e5f-d204-44a8-ac84-d9e14fc5e30b` |
| BN-078 | `turpentine` | Emissions / Emissions to water / Emissions to water, unspecified | `both_characterized` | `pending_track_a_cf_reconciliation` | `29061459-6556-11dd-ad8b-0800200c9a66` | `588b832c-4adc-4421-b81a-a1816a4157b1` |
| BN-079 | `turpentine` | Emissions / Emissions to water / Emissions to water, unspecified (long-term) | `both_characterized` | `pending_track_a_cf_reconciliation` | `2906145a-6556-11dd-ad8b-0800200c9a66` | `172c4e40-5de9-4622-8a88-ead3e2cebaba` |
| BN-080 | `uranium alpha` | Emissions / Emissions to water / Emissions to fresh water | `both_zero_cf` | `alias_to_canonical` | `9123b7f6-70fd-46d9-a5a0-6f02a7cad7a7` | `d4483ef3-6dee-4efc-8811-4f22a3a9ee7f` |
| BN-081 | `yttrium-90` | Emissions / Emissions to water / Emissions to fresh water | `cas_vs_no_cas` | `alias_to_canonical` | `58c15e59-c41a-4365-aabd-82a9de03940b` | `2717a849-c5da-4df2-8a66-a93ec53f9216` |
