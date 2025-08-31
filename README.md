# Bank term deposits

Estimate `y` from [Kaggle Playground S5E8](https://www.kaggle.com/competitions/playground-series-s5e8/data).

## Validation

A fixed 20% split (seed 42) is shared by all candidates. Classification splits preserve label proportions. Category codes use training levels only. The winning model is refit on all training rows. Model selection uses this same holdout, so the estimates may be optimistic.

The extended model adds `contacted=x.pdays.ge(0), seconds_per_attempt=x.duration/x.campaign.clip(lower=1)` to the original predictors.

| Model | AUC |
|---|---:|
| constant | 0.5000000 |
| tree | 0.9265411 |
| boost | 0.9624441 |
| extended | 0.9621541 |

Call duration is only known after contact. This score does not measure pre-call targeting.

## Reproduce

Place the CSV files listed in inputs.sha256 under `data/`. From the repository root, use Python 3.12 in a fresh virtual environment.

```sh
python -m pip install -r requirements.txt
shasum -a 256 -c inputs.sha256
OMP_NUM_THREADS=2 OPENBLAS_NUM_THREADS=1 python train.py
python -m unittest
```

The local submission.csv stays outside Git. No leaderboard submission is included.

Git author and committer dates were reconstructed retrospectively to reflect a 2025 study schedule.
