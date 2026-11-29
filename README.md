# Pulsar Candidate Classification

Classifies HTRU2 radio-signal candidates as pulsars or radio-frequency interference (RFI), then
stress-tests the trained models on the Kaggle Playground S3E10 synthetic set (`train.csv`).

Everything lives in [`ml_pulsar.ipynb`](ml_pulsar.ipynb).

## Data

| File | Source | How it is loaded |
| --- | --- | --- |
| `train.csv` (repo root) | Kaggle Playground Series S3E10, 117,564 rows | Read directly from the repo root |
| `data/htru2.csv` | UCI HTRU2 (`id=372`), 17,898 rows | Downloaded from UCI on the first run, then cached |

The first run needs internet for the UCI download (it can take a couple of minutes). After that the
notebook runs offline. `data/` is git-ignored, so each machine builds its own cache.

## Setup

Requires Python 3.10 or newer. Run these from the repository folder.

**Windows (PowerShell)**

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

With [uv](https://docs.astral.sh/uv/) instead: `uv venv` then `uv pip install -r requirements.txt`.

## Run

```bash
python -m jupyter lab ml_pulsar.ipynb
```

Start Jupyter from the repo folder (or any subfolder): the notebook finds the project root by
looking for `train.csv`. To run the whole notebook headless:

```bash
python -m nbconvert --to notebook --execute --inplace ml_pulsar.ipynb
```

Figures are written to `figures/` and zipped to `htru2_presentation_figures.zip`; both are git-ignored.

## Working together

- Clear outputs before committing (Jupyter: *Edit → Clear Outputs of All Cells*) to keep diffs small
  and avoid merge conflicts in the notebook JSON.
- `.gitattributes` normalizes line endings, so Windows and macOS/Linux checkouts produce the same diffs.
- Use `python -m ...` (as above) with the venv activated, so commands run from this project's
  environment and not from another install on your PATH such as Anaconda.
