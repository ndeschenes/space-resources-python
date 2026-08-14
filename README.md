# Month 1 — Python Foundations for Space Resources

Scientific Python fluency (NumPy → pandas → matplotlib), taught through lunar and space-resources problems. Every module's exercises build toward the Month 1 deliverable: an applied notebook analyzing real LRO LOLA topography.

**Capacity assumption:** 10–15 hr/week, ~4.5 weeks. Daily Python minimum 30 min.

**Schedule note:** the original plan dated Month 1 as June 2026. Starting late July shifts everything right by ~2 months unless later months compress. Track this deliberately — the Dreyer package moves from January to ~March 2027 if nothing compresses.

---

## How this course works

1. Work through the module notebook top to bottom. Type the code — don't copy-paste.
2. Complete the exercises (marked `# EXERCISE`). Solutions are at the bottom of the notebook; don't look until you've attempted them.
3. Commit your completed notebook to your GitHub repo.
4. Report back with your completed notebook and anything that confused you. The next module is calibrated to what you struggled with and gets harder.

## Module sequence

| Module | Topic | Anchor reading | Est. hours |
|---|---|---|---|
| 1 | NumPy: arrays, vectorization, broadcasting, masking + first real LOLA data | Vanderplas Ch. 2 | 10–12 |
| 2 | pandas: Series, DataFrames, groupby, merging — lunar site catalogs | Vanderplas Ch. 3 | 10–12 |
| 3 | matplotlib: publication-quality figures — maps, profiles, comparisons | Vanderplas Ch. 4 | 8–10 |
| 4 | Capstone: full LOLA topography analysis notebook + repo polish | — | 10–12 |

Module 1 is in this folder (`module1_numpy_lunar_foundations.ipynb`). Modules 2–4 are issued as you complete each one.

## Primary sources (all verified accessible, July 2026)

- **VanderPlas, *Python Data Science Handbook*** — free, full text: https://jakevdp.github.io/PythonDataScienceHandbook/ (also in your project files as the 2016 O'Reilly markdown). Ch. 2 = NumPy, Ch. 3 = pandas, Ch. 4 = matplotlib.
- **McKinney, *Python for Data Analysis*** — in your project files. Ch. 4 (NumPy) and Ch. 5–10 (pandas) are the best second angle when Vanderplas is too terse. McKinney wrote pandas.
- **Johansson, *Numerical Python*** — in your project files. Ch. 2 (NumPy) goes deeper on memory layout and performance than Vanderplas. Optional depth.
- **NumPy official documentation** — https://numpy.org/doc/stable/ (the user guide's "NumPy fundamentals" section is authoritative on broadcasting rules).
- **LOLA gridded data (LDEM)** — MIT archive: https://imbrium.mit.edu/DATA/LOLA_GDR/CYLINDRICAL/IMG/ ; PDS Geosciences Node: https://pds-geosciences.wustl.edu/missions/lro/lola.htm

## Non-Python tasks this month (from your plan)

- Re-read your JHU thesis and one Foster or Khurgin paper.
- Read the SPRS 501 syllabus; skim Sowers 2018 CLPA to preview Month 2.

## Month 1 deliverable checklist

- [ ] GitHub repo created (suggested name: `space-resources-python`)
- [ ] Modules 1–3 notebooks completed and committed
- [ ] Capstone LOLA analysis notebook (Module 4)
- [ ] `requirements.txt` committed; repo README describes each notebook
- [ ] Clean commit history (commit per work session, meaningful messages)

## Setup

See `SETUP.md`. Ten minutes once Python and VS Code are installed.
