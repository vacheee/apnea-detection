# Sleep Apnea Detection

> ⚠️ **Work in progress.** The notebook is under active development: architectures, post-processing and results are not finalized and may change.
>
> 🌐 **Translation coming soon.** The notebook (comments and markdown cells) is currently written in French. An English translation will be added.

Automatic, second-by-second detection of sleep apnea events from polysomnography (PSG) signals, using deep learning (Keras / TensorFlow).

## Context

Sleep apnea is one of the most common breathing-related sleep disorders. It is characterized by repeated episodes of apnea (breathing stops) and hypopnea (insufficient breathing), which can fragment sleep and lead to daytime sleepiness and cardiovascular issues. It is widely under-diagnosed: diagnosis requires a night of polysomnography, which a trained expert then scores manually, event by event. This is time-consuming and hard to scale, so automated detection could make diagnosis more efficient.

This project addresses the **Dreem sleep apnea detection challenge**: build a model that detects apnea events from PSG data, scored by a consensus of human experts.

## Task

- **Input**: windows of 90 s containing 8 physiological signals sampled at 100 Hz (9,000 points per signal).
- **Output**: a binary segmentation mask of 90 labels per window, sampled at 1 Hz (0 = no event, 1 = apnea).
- **Metric**: event-level F1 score.
  - An apnea event is a run of consecutive 1s in the mask.
  - A predicted event is a true positive if its IoU (Jaccard index) with a ground-truth event is above 0.3; otherwise it is a false positive. A ground-truth event with no match is a false negative.
  - TP, FP and FN are summed over all windows before computing the F1 score.

## Data

The data is not included in this repository (it comes from the challenge). Place the files in `data/`, or point to another folder with the `APNEE_DATA_DIR` environment variable.

| File | Content |
|---|---|
| `X_train.h5` | 4,400 training windows, one per row, 72,002 columns each (see below) |
| `X_train.csv` | IDs of the training windows |
| `y_train.csv` | Segmentation masks: sample ID + 90 columns `y_0 … y_89` (integer 0 or 1) |

The training set comes from 44 nights (200 non-overlapping windows sampled per night), recorded on 21 subjects. A test set of 4,400 windows is provided by the challenge (`X_test.h5`, `X_test.csv`); it is not used in the notebook yet.

**Column layout of `X_train.h5`:**

| Columns | Content |
|---|---|
| 0 | Sample index |
| 1 | Subject index |
| 2 – 9001 | Abdominal belt (abdominal contraction) |
| 9002 – 18001 | Airflow (respiratory airflow) |
| 18002 – 27001 | PPG (photoplethysmogram, cardiac activity) |
| 27002 – 36001 | Thoracic belt (thoracic contraction) |
| 36002 – 45001 | Snoring indicator |
| 45002 – 54001 | SpO2 (blood oxygen saturation) |
| 54002 – 63001 | C4-A1 (EEG derivation) |
| 63002 – 72001 | O2-A1 (EEG derivation) |

## Notebook contents (`projet_apnee.ipynb`)

1. **Exploratory analysis**: event durations and gaps, sensor quality (saturation, constant values, invalid SpO2), normal vs. apnea comparison, cross-correlations computed with FFT.
2. **Validation**: subject-wise `GroupKFold`. Windows from the same subject (and the same night) are strongly related, so splitting by window would leak information. With only 44 nights for 21 subjects, splitting by subject was preferred over splitting by night.
3. **Normalization**: robust scaling (median / IQR), chosen because the signals contain many outliers, then a per-subject variant.
4. **Models** (Keras / TensorFlow): wide 1D CNN, temporal CNN, CNN + Transformer, CNN on per-second statistics, reduced-resolution versions (CNN, GRU, Transformer).
5. **Evaluation**: event-level F1 as defined above, with decision threshold search.
6. **Post-processing**: Gaussian smoothing, morphological closing, removal of short events.

## Installation and usage

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook projet_apnee.ipynb
```

A GPU is recommended for training. Architecture comparison tables are written to `results/`.

## To do

- Finalize and compare architectures
- Stabilize prediction post-processing
- Evaluate on the test set
- Translate the notebook to English
