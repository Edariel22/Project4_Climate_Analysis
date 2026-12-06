# Climate Analysis & Prediction

**Applied machine learning · Time-series forecasting · Statistical evaluation**

A collaborative university research project investigating climate trends, temperature forecasting, climate-zone clustering and weather-event classification. The repository includes a reproducible Python/Jupyter workflow, saved model comparisons, a formal IEEE-style report and supporting validation records.

**Team 4:** Elias D. Medina Galan and Miguel De Jesus Rosa · UAGM Gurabo · 2026

## Results at a glance

| Metric | Reported result |
|---|---:|
| Comparative result rows | 245 |
| Forecast locations | 10 cities |
| Mean selected 1-month forecast MAE | 0.855 °C |
| Mean selected 12-month forecast MAE | 0.922 °C |
| Mean 12-month MAE reduction vs. prior-year baseline | 21% |
| Rain classification F1 | 0.640 |
| Heat classification F1 | 0.493 |

[Read the IEEE report](report/Project4_Team4_IEEE_Report.pdf) · [Explore the notebook](notebooks/Project4_Team4.ipynb) · [View validation evidence](docs/VALIDATION.md)

## Engineering approach

The analysis compares multiple regressors against a seasonal baseline, uses date-ordered evaluation for forecasting and event classification, and examines clustering agreement with reference climate categories. Forecast issue and target dates, model settings, data coverage and saved outputs support reproducibility. The project is collaborative coursework; the results are team findings, not claims of independently authored production ML software.

The documented clean Windows run completed 27 notebook code cells. See the validation notes for the distinction between the original analysis, later execution and readability edits.

Run the targeted synthetic-fixture checks from the repository root after installing dependencies:

```sh
python -m unittest discover -s tests
```

These checks cover selected baseline and coverage behavior, not all model training or scientific conclusions.

## Research questions

We use historical climate and weather records to answer four questions:

1. Has global warming sped up since 1975?
2. How well can we forecast monthly city temperatures 12 months ahead?
3. Do city groups found without labels match known climate zones?
4. Can we predict tomorrow's rain or heat, and are hot days becoming more common in San Juan?

## Main files

| File | What it is |
|---|---|
| [notebooks/Project4_Team4.ipynb](notebooks/Project4_Team4.ipynb) | The full analysis: code, plots, and saved results |
| [report/Project4_Team4_IEEE_Report.pdf](report/Project4_Team4_IEEE_Report.pdf) | The final 12-page IEEE report, including references and the team contribution statement |
| [slides/Project4_Team4_Presentation.pdf](slides/Project4_Team4_Presentation.pdf) | The 12-slide presentation ([editable PowerPoint](slides/Project4_Team4_Presentation.pptx)) |
| [poster/Project4_Poster.pdf](poster/Project4_Poster.pdf) | The final Engineering Day project board poster |
| [outputs/phase1/master_model_comparison.csv](outputs/phase1/master_model_comparison.csv) | All 245 model results in one table |

## What we found

- **Warming:** about +0.036°C per decade from 1850–1974 and +0.164°C per decade from 1975–2015, roughly 4.6 times faster.
- **Forecasts:** the chosen city models are off by 0.855°C on average one month ahead and 0.922°C twelve months ahead. At twelve months, they cut the error by 21% on average compared with using last year's temperature.
- **Climate zones:** the temperature-based groups match Köppen zones only weakly (ARI 0.06), mostly because rainfall is not included.
- **Rain and heat:** rain prediction reaches F1 0.640 and heat prediction F1 0.493. San Juan gains about 0.85 hot days per year, but this trend is not statistically certain.

These are tests on past data. The models are not ready for live weather warnings.

## How to run

**In Google Colab:** open the [team notebook](https://colab.research.google.com/drive/1RuUMDKWYnloyxGTN7VvgyQ9vIT4PtUXs), pick a Python 3 CPU runtime, and choose **Runtime → Run all**. The first cells install the packages and download the data. The city file and model searches take a while.

**On your own computer:**

```bash
pip install -r requirements.txt
jupyter lab notebooks/Project4_Team4.ipynb
```

Then run the cells from top to bottom. Data downloads go to `data/raw/` and are reused on later runs. Conda users can run `conda env create -f environment.yml` instead.

Running the notebook again overwrites the saved tables in `outputs/` and the images in `figures/`.

## How to get the data

The notebook downloads everything automatically. Raw data is not stored in this repository. See [data/README.md](data/README.md) for sources, links, and the chosen cities and station.

## Folder layout

```
README.md          this file
requirements.txt   pinned package versions
environment.yml    optional conda environment
notebooks/         the final notebook
src/               helper functions
scripts/           data download, station check, submission check
tests/             unit tests for the helper functions
data/README.md     data sources and download notes (no raw data)
figures/           PNG figures from the notebook
outputs/           saved result tables (outputs/phase1/ holds all five phases)
report/            final IEEE report PDF
slides/            presentation PDF and PowerPoint
poster/            final Engineering Day project board poster
docs/              assignment, design choices, station choice, and checks
```

## More detail

- [Reading guide](docs/READING_GUIDE.md): a short path through the project and key terms
- [Design choices](docs/DECISIONS.md) and [station choice](docs/STATION_SELECTION.md)
- [Requirement map](docs/RUBRIC_ALIGNMENT.md) and [validation notes](docs/VALIDATION.md)
- [Assignment handout](docs/Project4_Climate_Analysis.pdf)
