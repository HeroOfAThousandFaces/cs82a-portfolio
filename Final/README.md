# CS 82A Final Project: Duration and Resolution Outcomes in AI Copyright Lawsuits

**Author:** Marc Hands-Wright
**GitHub Repository:** https://github.com/HeroOfAThousandFaces/cs82a-portfolio
**Dataset:** [AI Lawsuit Tracker] - (http://ailawsuittracker.com) - ('ai-lawsuits.csv', n = 409 cases, CC BY 4.0 License)

## Research Question
Do AI copyright infringement lawsuits differ significantly from non-copyright AI lawsuits in total case age ('2026-12-02' minus 'filed'), days to latest recorded status ('status_date' mius 'filed'), and case resolution status ('open' vs. 'resolved' or 'ended')?

###Ethics, Licensing, & AI Disclosure
* **License & Attribution:** Date is sourced from the AI Lawsuit Tracker under a **CC BY 4.0** license.
* **Privacy and PII:** All records represent public federal/international court dockets and regulatory filings; no private personally identifiable information (PII) was collected or exposed.
* **AI Use Disclosure:** Generative AI was used to brainstorm research framing, structure visualization syntax, and proofread documentation.

* ## Key Findings and Limitations

### Summary of Statistical Findings
**Significantly Longer Active Case Age for Copyright Lawsuits (p = 0.0267):** Across all 409 AI lawsuits, copyright case have been active significantly longer than non-copyright AI cases (median **365.5 days** vs **316.0 days**; mean **488.6 days** vs **420.7 days**; Mann-Whitney U = 23,239.5, p = 0.0267

![Total Case Age Comparison](images/chart1_total_case_age_comparison.png)

**Days to Recorded Status Update (p = 0.3128):** Among the 119 cases with a recorded 'status_date', copyright cases show a higher median duration (**274.5 days** vs **160.0 days**, though high variance and smaller sample size ('n = 42' copyright) yield a non-significant difference.

**Case Resolution Status (p = 0.1268):** **81.7%** of copyright cases remain 'open'compared to **73.8%** of non-copyright cases ($\chi^2 = 4.13$, dof = 2, p = 0.1268).

![Case Status Breakdown](images/chart2_status_breakdown.png)

**Filing Surge & Top Copyright Defendants:** AI copyright filings surged significantly during the period between 2023 and 2026 alongside non-copyright AI litigation, concentrated heavily around the major foundational-model developers.

![Filings by Year](images/chart3_filings_by_year.png)
![Top Copyright Defendants](images/chart4_top_copyright_defendants.png)

**Predictive Modeling (Extra Credit):** A stratified 75/25 Logistic Regression model predicting whether a lawsuit is closed ('resolved'/'ended') achieved **75%** test accuracy ('n_test' = 103), demonstrating how filing year, lawsuit category, plaintiff type, and class-action status relate to case closure.

### Limitations
**Right-Censored Active Cases:** Over 77% of cases ('316/409') remain open and final resolution durations cannot yet be observed as litigation is ongoing.
**Approximate Filing Dates:** '25' records use estimated month/year precision ('filed_precision'), introducing minor day-level noise.
**Settlement Opacity:** Cases marked 'resolved' or 'ended' include confidential settlements, dismissals, and partial rulings, which all carry significantly different legal meanings.

## Reproduction
** This repository's contents can be cloned and its results replicated with 'pandas', 'numpy', 'seaborn', 'matplotlib', 'scipy', and scikit-learn' installed.
** Open 'FinalProject.ipynb' and run cells from top-to-bottom.
** 'ai-lawsuits.csv' is included in this folder


