# WVHEPC grant site audit

**January 1, 2027 · Follow-up after the director review.** The initial corrections were merged. The original audit below records the earlier state of the site.

Checked all 6 Summer/Fall rates for 2 target schools against both county and combined WVHEPC exports for 2023–25. All matched. The West Virginia benchmarks were 47.4%, 47.0% and 47.0%, respectively. See the [school comparison](../../data/school-comparison.csv) and the [source register](../../data/source-register.csv).

Recovered Weir’s [2025–26 handbook, p. 1](https://files-backend.assets.thrillshare.com/documents/asset/uploaded_file/2463/Whs/1d48ca45-4198-4791-9d35-4f9841d84b09/2025-2026_Student_Agenda.pdf?disposition=inline#page=1) and compared it with [2026–27, p. 1](https://files-backend.assets.thrillshare.com/documents/asset/uploaded_file/2463/Whs/ddaf650c-224b-4959-873f-2f7b7cf65233/2026-2027-STUDENT-HANDBOOK.pdf?disposition=inline#page=1). The first lists two counselors. The second lists one counselor and a social worker. Neither establishes FTE. John Marshall lists four surname groups. Linked the [2025–26 Hancock County course guide](https://files-backend.assets.thrillshare.com/documents/asset/uploaded_file/2463/Whs/f42a12fa-3b97-4e42-8497-b5806ebc1f71/2025-2026_updated_3.6.25.pdf?disposition=inline) directly. Confirm current staffing, course sections and capacity with the schools.

Enrollment totals, grades 9–12 enrollment, 2025 four-year cohorts and graduates, graduation rates, 2024–25 and 2025–26 attendance, and published district counselor ratios matched the WVDE source files used for comparison. These checks do not verify current school staffing or participant outcomes.

## Original audit

[Audited main revision](https://github.com/nathanhollister/2027Grant-App-WVHEPC/tree/264a729f4cf4ef7646cff9eb5c609de6467f991e) · [Review the proposed changes](https://github.com/nathanhollister/2027Grant-App-WVHEPC/compare/main...review/grant-audit-2027-01-01) · [Public site](https://nathanhollister.github.io/2027Grant-App-WVHEPC/)

## Findings across the three grant sites

- **WVU Tech** has one conflicting rate in two places. The Fayette district attendance figures are 93.34% in the published ZoomWV series and 92.44% in the [WVDE file](https://wveis.k12.wv.us/essa/data/2025/essa_data_a.csv). Hold four related comparisons. The [WVHEPC exports](https://public.tableau.com/views/College-GoingRateofWVPublicHighSchoolGraduates/Snapshot.pdf?:showVizHome=no&Grad%20Year%20%28copy%29=2025) end at Webster, so confirm the Westside and Wyoming County East 2024 and 2025 rates before using them. The draft restores six enrollment values, ten geography labels and six measure names. Use the workbook notes before citing the archived file.
- **Concord** has ten obscured historical school names and ten obscured enrollment values. The proposed changes restore them and link each enrollment to its [NCES 2024–25 archive record](https://nces.ed.gov/use-work/dataset/2024-25-common-core-data-ccd-universe-files-version-1a). Obtain dated staffing evidence for PikeView and Oak Hill before relying on the rolling news feeds.
- **WVHEPC** has a curriculum citation pointing to a homepage. The proposed S34 opens [Weir High School programs of study](https://whs.hancock.k12.wv.us/o/whs/page/programs-of-study). Keep UBMS deadlines separate from the regular UB competition.

## WVHEPC coverage

All ten pages, 570 page links and 76 distinct external URLs were checked. 62 URLs responded normally and 14 restricted automated checks. A restricted result does not establish a broken link.

| Static table cells containing digits | Count |
|---|---:|
| Compared with primary records | 291 |
| Recalculated from published inputs | 10 |
| Program-provided figures | 0 |
| Matched local files or extracts | 31 |
| Provisional | 0 |
| Link text displaced a figure | 0 |
| Conflicting values | 0 |
| Context, reference text or years | 87 |
| Total | 419 |

## Audit files

- [Full audit](2027-01-01_UB_Full_Audit.html) includes findings, source links, decision points, calculator tests and the limits of verification. Download the HTML file to read it in a browser.
- [Original nine-page audit](2027-01-01_UB_Site_Audit.html) is the initial sample. Its results are included once in the full review.
- [Table cell log](table-cells.csv) uses one-based table, data-row and physical column positions. Row names reflect the restored labels. The published column preserves the audited value or text excerpt.
- [External URL register](external-links.csv) covers all three sites, including 258 original destinations and two new review links. Request counts are deduplicated across sites. URLs with the same address and different fragments share a network test.

The review covered all site pages and checked workbook links. It did not independently certify every paragraph, workbook cell, current assignment or interactive report filter. Neither spreadsheets nor restricted source access should be treated as definitive evidence without confirming the year and population.
