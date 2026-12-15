# When should a clinical AI say "I'm not sure"?

**Uncertainty, selective prediction and conformal prediction on real clinical data**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lidaprogramer/clinical-ai-uncertainty/blob/main/day15_uncertainty_selective_prediction.ipynb)

A hands-on Python notebook about one practical question in clinical AI validation: which cases should a model decide on its own, and which should it hand back to a clinician?

## What the notebook covers

1. **Predicted probabilities as an uncertainty signal**: where the errors sit, and the blind spot of confidently wrong predictions.
2. **Selective prediction and the risk–coverage curve**: how the error rate falls when the model defers its least-confident cases, and how many cases that sends to clinicians.
3. **Split conformal prediction**: prediction sets with a coverage guarantee, why an average guarantee can under-cover the clinically important class, and how class-conditional (Mondrian) calibration restores it.

An exercise extends conformal prediction to numeric outputs (prediction intervals) and to a deferral plan for a coronary CT angiography (CCTA) stenosis AI.

## Run it

- **In the browser:** click *Open in Colab* above. It runs on the free CPU runtime in under a minute, with nothing to install.
- **Locally:** `pip install -r requirements.txt`, then open the notebook in Jupyter (Python 3.9 or later).

## Data

No data files are stored in this repository. The notebook loads two public, de-identified datasets that ship with scikit-learn:

- **Breast Cancer Wisconsin (Diagnostic)**: 569 patients with a breast mass, University of Wisconsin. UCI Machine Learning Repository, https://doi.org/10.24432/C5DW2B
- **Diabetes**: 442 patients. Efron et al., *Annals of Statistics* 2004, https://doi.org/10.1214/009053604000000067

## Methods at a glance

scikit-learn pipelines (scaling + logistic regression; ridge regression) fitted on training data only, 5-fold cross-validated predictions, split conformal prediction written from scratch with NumPy, and 200 repeated random splits to show how much coverage varies from one study to the next.

## Key references

- Angelopoulos AN, Bates S. Conformal prediction: a gentle introduction. *Foundations and Trends in Machine Learning* 2023. https://doi.org/10.1561/2200000101
- Olsson H, et al. Estimating diagnostic uncertainty in artificial intelligence assisted pathology using conformal prediction. *Nature Communications* 2022. https://doi.org/10.1038/s41467-022-34945-8
- The notebook lists all 14 references it uses.

## Repository contents

| File | Description |
|---|---|
| `day15_uncertainty_selective_prediction.ipynb` | The notebook, with outputs and figures |
| `requirements.txt` | Python packages needed to run it locally |
| `LICENSE` | MIT licence |
