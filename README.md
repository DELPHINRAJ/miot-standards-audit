# MIoT Standards Audit: Scoring Basis

Scoring basis for the standards audit in:

> D. R. Kesari Mary, M. Rahimi Azghadi, and J. Joung, "Standardization of Maritime Communication Networks: A Survey, Cross-Body Audit, and Interoperability Agenda," submitted to *IEEE Communications Surveys & Tutorials*.

For each of the 71 audited specifications, this repository gives the edition scored, the score on each of the five rubric criteria (C1–C5), the rubric condition each score represents, and the basis for each score. All editions and scores refer to the review cutoff of **1 July 2026**.

## Files

| File | Content |
|---|---|
| `data/miot_standards_audit.xlsx` | Excel workbook with all tables below as sheets: `standards_scores`, `scoring_basis`, `rubric`, and `references` |
| `data/standards_scores.csv` | 71 specifications: ID, designation, body, edition at cutoff, tier, role, function, C1–C5 scores, documented scope and remaining MIoT gap, primary source, and source table (Tables V–VII) |
| `data/scoring_basis.csv` | One row per score (71 × 5 = 355): score, rubric condition applied, and basis for the score |
| `data/references.csv` | Full entry, as listed in the article's reference list, for each reference number [n] in `primary_source` (72 references), with the IDs of the specifications that cite it |
| `docs/scoring_rubric.md` | Definitions of every level of C1–C5, the decision rules, and worked examples (Table IV and Supplementary Table S3) |

## Criteria

| ID | Criterion |
|---|---|
| C1 | Conformance strength |
| C2 | Implementation completeness |
| C3 | MIoT boundary interworking |
| C4 | Security integration readiness |
| C5 | Cross-body lifecycle coordination |

**Score codes:** `H` High, `M` Medium, `L` Low, `L†` Low by scope (C3 only; counted as Low), `N/A` not applicable (excluded from the criterion's denominator).

**IDs:** V-01…V-12, VI-01…VI-31, and VII-01…VII-28 are the rows of Tables V, VI, and VII of the article, in printed order.

**Basis for score:** where the article or its supplement states the reason for a score, the basis cites it with its section or table. Otherwise, the basis is the documented scope and remaining MIoT gap recorded for that specification in Tables V–VII.

**Index (Table IX):** (2H + M) / (2n), where n is the number of applicable specifications.

## Notes

- **Edition marked †:** for restricted NATO instruments, the public record confirms the stated status but does not always expose the exact edition or promulgation date.
- **Primary sources:** no text from any standard is reproduced. Each specification can be obtained from its issuing body in the edition listed. Reference numbers [n] refer to the article's reference list; full entries are in `data/references.csv` and the `references` sheet.
- **License:** CC BY 4.0. Please cite the article above.

## Contact

Delphin Raj Kesari Mary (delphin87@cau.ac.kr); corresponding author Jingon Joung (jgjoung@cau.ac.kr), Chung-Ang University, Seoul, Korea.
