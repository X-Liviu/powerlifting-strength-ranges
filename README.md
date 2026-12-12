# Realistic Strength Ranges

Predicting a realistic range (P10-P90) for squat, bench press and deadlift from the other two lifts, sex, age and bodyweight, with quantile regression on OpenPowerlifting data.

Course project for Introduction to Data Science. Everything (problem, data, method, results and limitations) is explained inside the notebook: [`notebooks/realistic_strength_ranges.ipynb`](notebooks/realistic_strength_ranges.ipynb).

The 10-slide presentation, with speaker notes, is [`presentation/realistic_strength_ranges.pptx`](presentation/realistic_strength_ranges.pptx). It is made for Microsoft PowerPoint and uses fonts that come with Office (Rockwell, Gill Sans MT); other programs may replace them.

## Data

Download the Kaggle dataset [Powerlifting Database](https://www.kaggle.com/datasets/open-powerlifting/powerlifting-database) and unzip it. The notebook uses only `openpowerlifting-2024-01-06-4c732975.csv` (about 600 MB) and checks its sha256:

```
470202bfe7b58dda221dc2930a8bc943801ca986ff64b7a38b76118fe6314358
```

This project uses data from the [OpenPowerlifting](https://www.openpowerlifting.org) project.

## Run on Google Colab (recommended)

1. Open the notebook in [Google Colab](https://colab.research.google.com) (*File → Upload notebook*).
2. Upload the CSV with the **Files** panel (📁 icon).
3. *Runtime → Run all* (about 30-40 minutes on the free runtime). Nothing has to be installed or changed.

## Run on your own computer

```
git clone https://github.com/X-Liviu/powerlifting-strength-ranges.git
cd powerlifting-strength-ranges
python -m venv .venv
.venv\Scripts\activate            # Windows (macOS / Linux: source .venv/bin/activate)
pip install -r requirements.txt   # Python 3.13; same versions as Google Colab
```

Put the CSV in `data/raw/` (or next to the notebook), open the notebook in Jupyter or VS Code and run all cells (about 10 minutes on a 16-core computer). Tables and figures are written to `outputs/` next to the notebook.
