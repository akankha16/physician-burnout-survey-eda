# physician-burnout-survey-eda
Exploratory biostatistical and occupational health survey analysis of physician burnout, specialty risk profiles, and mental health indicators across 32 clinicians.
# Physician Burnout & Occupational Stress Exploratory Analysis

An exploratory survey and biostatistical analysis evaluating burnout severity, emotional exhaustion, specialty-level vulnerability, work settings, and mental health indicators across **32** physicians and residents (**34** survey variables).

* **Context:** Healthcare Advocacy & Qualitative/Quantitative Research Portfolio (Compiled during Content & Founder's Office Internship at The Doctor's Collective)
* **Tools:** Python (`Pandas`, `NumPy`, `SciPy`, `Matplotlib`, `Seaborn`)

---

## Key Analytical Findings

1. **Cohort Demographics & Work Settings:** Respondents were predominantly female (`68.8%`, $n = 22/32$), practicing in India (`78.1%`, $n = 25/32$), with `40.6%` ($n = 13/32$) working in private hospitals and `31.3%` ($n = 10/32$) in the `6–10` years of clinical experience bracket.
2. **Burnout Prevalence & Primary Drivers:** Borderline burnout was the most prevalent category (`43.8%`, $n = 14/32$), with work-life balance (`53.1%`, $n = 17/32$) identified as the leading primary driver of occupational stress.
3. **Specialty Risk Profiles:** Internal Medicine / General Medicine exhibited the highest severe burnout concentration (`50%` severe, `50%` moderate), while Cardiology and Oncology showed `100%` moderate burnout among sampled respondents.
4. **Statistical Hypothesis Testing:** A Chi-square contingency test evaluating burnout severity against self-harm indicators yielded $\chi^2 = 8.592$ ($p = 0.73734$), indicating no statistically significant association within this pilot sample ($n = 32$).

---

## Repository Contents

```text
├── physician_burnout_analysis.ipynb   # Exploratory data cleaning, Chi-square testing & Seaborn visualizations
└── README.md
