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

Git author and committer dates were reconstructed retrospectively to reflect a 2025 study schedule.
