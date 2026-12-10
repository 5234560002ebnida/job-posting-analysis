[한국어](README.md) | [日本語](README.ja.md) | **English**

# 📋 Job Posting Attributes vs. Bookmarks and Applications

A team project (5 people) that analyzed job postings, applications, bookmarks, company data, and 2022–2023 logs from a recruiting platform to find **which posting conditions are associated with more applicants**, and proposed **a pre-posting checklist and platform improvements**.

- **Data**: 142,649 postings, 296,001 applications, 401,311 bookmarks, 41,659 companies (2013–2024) + about 16.2 million log records (2022–2023)
- **Methods**: Welch t-test, Mann-Whitney U, χ² test, OLS and negative binomial regression (with company-level cluster correction), matching logs to applications
- **Deliverables**: [analysis report](docs/report.pdf) · [presentation](docs/presentation.pdf) (in Korean)

## My role

- **Preprocessing**: cleaned the raw application, job, and company data
- **Rebuilt the analysis notebook**: reorganized the final notebook in the order of the report (chapters 3 → 6) so every number and chart in the report could be reproduced from one notebook
- **Verified the results**: found and fixed errors in the report while reproducing it (effect sizes based on bookmarks mixed into an application-based table, and a chapter-5 table mixing two different negative binomial settings)
- **Set the multiple-comparison rules**: excluded job fields with small samples from the per-field regressions, reset the Bonferroni threshold, and compared the results with the Holm correction

## Key results

| Question | Result |
|---|---|
| **Which posting conditions get more applications?** | Postings allowing remote work got **+27.6%** applications even after controlling for job field, company size, always-open hiring, and year. Limiting the experience level to a single type cut applications by **−43.0%** (no difference between two and three types). The effect of disclosing salary depended on the method, so no conclusion was drawn |
| **Can one rule apply to every job field?** | No. The remote-work effect was significant only in software development, design, marketing, and planning/PM, and the loss from a single experience type was largest in planning/PM (−63.3%) and software development (−50.7%) |
| **Which companies should it start with?** | Companies with 11–200 employees. They post 43% of all postings, and 56.2% (34,865) of their postings missed both the remote-work and experience conditions |
| **When should the guidance appear?** | Before posting. For 30-day postings, **27.23%** of applications arrive in the first 3 days |

![Remote-work effect by job field](outputs/figures/jobfield_remote.png)

**Proposal** — Validate step by step: a pre-posting checklist for companies (experience types, remote work, key information by job field, missing fields) → job- and experience-based recommendations and a one-click apply experiment → an A/B test of a 72-hour exposure boost after posting.

## Troubleshooting

### 1. At first, a particular experience condition looked best
- **Situation**: In a simple comparison, one combination among postings that accepted several experience types looked the most effective.
- **Suspected cause**: Those postings might be concentrated in job fields and company sizes that attract more applications anyway.
- **How I checked**: Compared again with a negative binomial regression controlling for job field, company size, always-open hiring, and year.
- **Result and decision**: The difference between two and three types disappeared; only "limited to one type" stayed lower, at −43.0%. The proposal changed to "don't narrow the experience level to a single type."
- **Lesson**: The first comparison is only a starting point; draw conclusions after removing the confounders.

### 2. A few companies posted a very large number of jobs
- **Situation**: Postings from the same companies made up a large share of the data.
- **Suspected cause**: Postings from the same company are similar, so the sample looks bigger than it really is and p-values become too small.
- **How I checked**: Re-ran the tests with company-level cluster correction.
- **Result and decision**: The salary-disclosure effect was no longer significant (p=0.27), so instead of hiding it, I marked it "no conclusion" and left it out of the findings.
- **Lesson**: Controls correct the effect size; cluster correction makes the p-value honest. They do different jobs.

### 3. The report, slides, and code showed different numbers
- **Situation**: Near the end of the project, the numbers in the three documents didn't match, and one sentence interpreted a result in the opposite direction.
- **Suspected cause**: Numbers from earlier analyses had survived while several people edited the documents.
- **How I checked**: Reorganized `03_analysis.ipynb` in the order of the report (chapters 3 → 6), ran it from scratch, and checked every number.
- **Result and decision**: Found, among others, a bookmark-based effect size (d) in an application-based table and a chapter-5 table mixing an old and a new model (differing in whether the dispersion parameter was fixed), and shared them split into "must fix" and "optional."
- **Lesson**: You can trust a result only when every deliverable says the same thing.

**Other decisions**: Because the same regression was repeated for each job field, I judged that a multiple-comparison correction was needed; after excluding fields with small samples (investment, game development, hardware development), I reset the Bonferroni threshold (α=0.0071) and compared the results with the Holm correction.

## Data flow

```
Raw CSVs (data/raw, not included)
 ├─ job / jobaddress / jobbookmark ──► 01_preprocessing/job.ipynb ──────────► job·jobaddress·jobbookmark_processed.csv
 ├─ Application ────────────────────► 01_preprocessing/application.ipynb ──► application.csv
 ├─ company / companyaddress / fund ─► 01_preprocessing/company*.ipynb ─────► company_clean, companyaddress_clean2,
 │                                                                            companyfund_clean, merged_fund_KRW_USD_no_average.csv
 └─ log_2022 / log_2023 (data/logs, not included) ► 01_preprocessing/log.ipynb
                                    │
                                    ▼
 02_integration/integrated_job.ipynb          ──► integrated_job.csv         (1 row = 1 posting)
 02_integration/integrated_application.ipynb  ──► integrated_application.csv (1 row = 1 application)
 02_integration/log_application_match.ipynb   ──► pre_application_logs.csv   (logs just before applying)
                                    │
                                    ▼
 03_analysis.ipynb (in the order of report chapters 3–6)
```

## Folder structure

```
.
├── notebooks/
│   ├── 01_preprocessing/   # raw → cleaned (postings, applications, companies, funding, addresses, logs)
│   ├── 02_integration/     # cleaned → integrated tables, matching applications to logs
│   └── 03_analysis.ipynb   # final analysis (outputs included)
├── data/                   # place for raw and cleaned data (not included)
├── outputs/figures/        # analysis charts
└── docs/
    ├── report.pdf          # analysis report (Korean)
    ├── presentation.pdf    # presentation (Korean)
    ├── data_spec.xlsx      # table specification
    └── log_spec.pdf        # log URL specification
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/03_analysis.ipynb
```

- The data was provided by the training program and is not included. The notebook is saved with its outputs, so you can read the results directly.
- To run from scratch, put the raw data in `data/raw/` and run `01_preprocessing` → `02_integration` → `03_analysis` in order.
- Log-based analyses (chapter 4.2, browsing before applying; chapter 6.2, log request volume) are skipped when `data/logs/` is empty. Their results are in chapters 4.2 and 6.2 of the [report](docs/report.pdf).

## Notes

- Re-running the notebook gives almost the same values as the report, but a few differ slightly because the code was cleaned up after the report was written. For example, the expected effect in chapter 5.4 (report +21,715 / notebook +22,335) and the share of non-bookmarked applications in chapter 4.2 (report 91.3% / notebook 91.4%). The direction of every conclusion is the same.
- This is an analysis of observational data and does not prove causation; limitations are summarized in chapter 8 of the report.

## About the data

The raw data and the cleaned data derived from it were provided by the training program and are not included. Charts and summary results are in `outputs/` and `docs/`, and the notebook is saved with its outputs.
