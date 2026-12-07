# Rise, fall and return: the life of baby names in the USA

Probability & Statistics mini-research project, UCU.
Team: Anna Ring, Anna Dizhak, Anastasiia Kvasovets.

We study how the popularity of baby names changes over time and test three hypotheses:

* **H1.** After a popular film or TV series is released, the names of its main characters become more popular (sign test, Wilcoxon signed-rank test).
* **H2.** Names that were popular around 1920 and forgotten by 1970 grow today more often than other names with the same popularity (the "hundred-year rule"; two-proportion z-test, Fisher's exact test).
* **H3.** What happens with names after they leave the top-10 depends on sex: girls' names fall deeper than boys' names (Pearson χ² test of independence).

## Data

* **USA:** US Social Security Administration baby names, 1880–2025 (https://www.ssa.gov/oact/babynames/limits.html). Names given to fewer than 5 babies in a year are not published.
* **Poland:** first names of babies from the PESEL register, 2000–2025 (https://dane.gov.pl/pl/dataset/219,imiona-nadawane-dzieciom-w-polsce). Used only as a comparison.
* **Films and series (H1):** the 5 highest-grossing films worldwide for every year 2000–2022 (Box Office Mojo) and the 150 most-rated English-language TV series of 1990–2022 (IMDb). The list of titles and characters is written in the notebook.

The SSA files are not stored in git: the notebook unpacks `names.zip` into `data/` on first run. The Polish files are stored in this repo in the folder `poland/`.

## Main notebook

* `final_report_notebook.ipynb`: all code and outputs of the final report, in the order of the report:
  * Part 0: data and exploratory analysis (Section 2, Figures 1–3);
  * Part 1: H1, names from films and series;
  * Part 2: H2, the hundred-year rule (and Appendix A);
  * Part 3: H3, fate of former top-10 names.

## Working notebooks

These are the notebooks the main notebook was built from. They also contain extra analysis that is not part of the final report.

* `part_A_zipf.ipynb`: descriptive statistics for 2025, histogram and rank–frequency plot.
* `part_B_diversity.ipynb`: diversity of names over time, stability of the top-10, length of top-10 spells.
* `part_C_poland_forecast.ipynb`: Polish data, USA vs Poland, a first logit model for the 2027 top-10.
* `part_H1_films.ipynb`: H1, names from films and series.
* `part_H2_hundred_years.ipynb`: H2, the hundred-year rule.
* `part_H3_top10_fate.ipynb`: H3, fate of former top-10 names.

## Setup

1. Download `names.zip` (national data) from the SSA page and put it into the root of your Google Drive (My Drive).
2. Download all CSV files from the folder `poland/` of this repo and put them into a folder `poland` in My Drive.
3. Open the notebook in Google Colab: File → Open notebook → GitHub tab → paste this repo's URL.
4. Runtime → Run all, and allow access to Drive when asked.

To save changes back here: File → Save a copy in GitHub (keep "Include outputs" on, so the plots are visible on GitHub).
