# MIoT Standards Audit: Scoring Basis and Screening Register

**Version 1.5 (December 2026)** · review cutoff: **1 July 2026** · license: CC BY 4.0

Data supporting the standards audit in:

> D. R. Kesari Mary, M. Rahimi Azghadi, and J. Joung, "Standardization of Maritime Communication Networks: A Survey, Cross-Body Audit, and Interoperability Agenda," prepared for *IEEE Communications Surveys & Tutorials*.

The repository contains the disposition of all 208 normalized candidate records screened for the audit (71 retained, 137 excluded) and, for each of the 71 retained specifications, the edition scored, the score on each of the five rubric criteria (C1–C5), the rubric condition each score represents, the basis for each score, and, where the primary text is accessible, the clause or section of the specification that supports it. All editions, statuses, and scores refer to the review cutoff of 1 July 2026.

## How to cite this dataset

Please cite the article above and the archived dataset:

> D. R. Kesari Mary, M. Rahimi Azghadi, and J. Joung, *MIoT Standards Audit: Scoring Basis and Screening Register*, version 1.5 [Data set], Zenodo, 2026. DOI: [10.5281/zenodo.25227328](https://doi.org/10.5281/zenodo.25227328)

The DOI above is the concept DOI, which always resolves to the latest version; each released version also has its own DOI, shown on the Zenodo record of that version. Version 1.5 adds the supplementary material of the submitted article (`supplementary_v10.pdf`); the data files are unchanged from version 1.4. Corrections are released as later versions.

## Files

| File | Content |
|---|---|
| `data/screening_register.csv` | All 208 normalized candidate records (Supplementary Tables S1 and S4): designation, body, origin, edition/status at cutoff, disposition, audit ID of retained records, exclusion code (E1–E7), first failed screening gate, and the scope and primary exclusion rationale of Table S1 |
| `data/standards_scores.csv` | 71 retained specifications: ID, designation, body, edition at cutoff, tier, role, function, C1–C5 scores, documented scope and remaining MIoT gap, primary source, source table (Tables V–VII), availability of the primary text, and the official page of the specification (`official_page`) |
| `data/scoring_basis.csv` | One row per score (71 × 5 = 355): score, rubric condition applied, basis for the score, primary source, and the supporting evidence (status, location, source, availability) |
| `data/references.csv` | Full entry of each reference [n] cited in `primary_source`, as listed in the article (47 references), with a short title and the IDs of the specifications that cite it |
| `data/miot_standards_audit.xlsx` | The tables above as sheets of one workbook, with the rubric |
| `supplementary_v10.pdf` | Supplementary material of the submitted article (Supplementary Tables S1–S4 referred to in this README) |
| `docs/scoring_rubric.md` | Definitions of every level of C1–C5, the decision rules, and worked examples (Table IV and Supplementary Table S3) |

## Criteria and codes

| ID | Criterion |
|---|---|
| C1 | Conformance strength |
| C2 | Implementation completeness |
| C3 | MIoT boundary interworking |
| C4 | Security integration readiness |
| C5 | Cross-body lifecycle coordination |

- **Score codes:** `H` High, `M` Medium, `L` Low, `L†` Low by scope (C3 only; counted as Low), `N/A` not applicable (excluded from the criterion's denominator).
- **IDs:** V-01…V-12, VI-01…VI-31, and VII-01…VII-28 are the rows of Tables V, VI, and VII of the article, in printed order.
- **Index (Table IX):** (2H + M) / (2n), where n is the number of applicable specifications.

## Screening register

Each record was checked in the order R0, I1, N1, N2, I2, I3, I4 (Table III of the article); the first failed gate sets the single exclusion code (I1 → E4/E5; N1–N2 → E1; I2 → E7; I3 → E2, E3, or E6; I4 → E6). Multi-part families printed as one row in Table S4 (`s4_entry`) are listed as one record per independently designated part, as counted in the article. Columns that apply to only one disposition are left empty for the other: `exclusion_code`, `first_failed_gate`, `s1_scope`, and `s1_primary_exclusion_rationale` are filled for excluded records only (Supplementary Table S1 lists only excluded records); `audit_id` is filled for retained records only; `s4_entry` is filled only when the record is one part of a family printed as a single row in Table S4. Totals: 71 retained (12 subsea, 31 surface/shipboard, 28 data/semantic/service) and 137 excluded (E1 12, E2 22, E3 17, E4 21, E5 20, E6 45, E7 0).

## Evidence fields

- **`primary_source`** gives the citation as printed in the article (e.g., `[22, STANAG 4748]`); **`primary_source_title`** gives a short title, so that the source stays identifiable if reference numbers change.
- **`priority`** marks the scores on which the main findings of the article rest: every applicable C3 score (boundary interworking, 17), every applicable C4 score (security, 51), and every High score (65). This gives 129 rows, because 4 High scores are also C4 scores. A clause or section location is given for 115 of these 129 rows; for the other 14, `evidence_location` states why none is given.
- **`evidence_location`**: the clause, section, annex, or table of the scored edition that supports the score. Only locations are given; no text from any standard is reproduced. For a Low or L† score, the location can be the scope clause, or a statement that the document contains no clause providing the capability. Where no clause is cited, the cell states why (N/A score, basis in Tables V–VII, or full text not publicly available).
- **`evidence_source`**: the publicly accessible document or official page used for the location; where no clause is cited, the official page of the specification.
- **`evidence_status`** takes one of these values:

| Value | Meaning | All rows | Priority rows |
|---|---|---|---|
| `full_text` | Location in the official full text of the scored edition | 51 | 47 |
| `full_text_absence` | Full text checked; no clause provides the capability (supports Low or L†) | 5 | 5 |
| `public_preview` | Location in the public preview of the standard (table of contents and scope), available from the issuing body's catalogue page given in `evidence_source` | 53 | 53 |
| `public_description` | Location from the issuing body's public description of the document structure | 5 | 5 |
| `referenced_documents` | Umbrella standard; the supporting provisions are in the documents it normatively references | 5 | 5 |
| `access_restricted` | Full text not available to the public (NATO document); `evidence_source` gives the public NSO record | 9 | 7 |
| `not_openly_available` | Full text sold or members-only, without a clause-level public preview; `evidence_source` gives the public page | 5 | 3 |
| `article_statement` | No clause location listed; the basis is a statement in the article (`basis_for_score`): the documented scope and remaining gap in Tables V–VII (92 rows), or a specific statement in the text or Supplementary Table S3 (13 rows) | 105 | 4 |
| `not_applicable` | N/A score | 117 | 0 |

- **`evidence_access`** gives the availability of the primary text to readers: `full text` (freely available), `public summary only` (the full text is sold, subscription-based, or members-only, and only a catalogue page, abstract, or preview is public), or `restricted` (NATO document not available to the public).
- **Material used by the authors.** For specifications marked `public summary only` or `restricted`, the authors did not have the full text, except for four specifications: IEEE Std 1588-2019 and IEEE Std 1451.0-2024, which were checked against the full text available through institutional access, and IMO SOLAS and IMO GMDSS, which were scored on SOLAS chapter IV as published in IMO resolution MSC.496(105). For all other such specifications, the scores and evidence locations rest on the publicly available scope, abstract, table of contents, preview, or official record (`evidence_status` `public_preview`, `public_description`, `not_openly_available`, `access_restricted`, or `article_statement`).

## Scoring procedure

The C1–C5 scores were assigned by the first author using the predefined rubric (Table IV) and the available authoritative documentation of each standard, and were then reviewed and discussed by the co-authors. The scores were not independently double-coded, so no inter-rater agreement statistic is reported (Sections II-D and VII-F of the article).

## Notes

- **Edition marked †:** for restricted NATO instruments, the public record confirms the stated status but does not always expose the exact edition or promulgation date.
- **Primary sources:** no text from any standard is reproduced. Each specification can be obtained from its issuing body in the edition listed.

## Contact

Delphin Raj Kesari Mary (delphin87@cau.ac.kr); corresponding author Jingon Joung (jgjoung@cau.ac.kr), Chung-Ang University, Seoul, Korea.
