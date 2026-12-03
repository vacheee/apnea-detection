# Sleep Apnea Detection

> ⚠️ **Work in progress.** The notebook is under active development: architectures, post-processing and results are not finalized and may change.
>
> 🌐 **Translation coming soon.** The notebook (comments and markdown cells) is currently written in French. An English translation will be added.

Second-by-second prediction of sleep apnea events from physiological signals.

## Data

The data is not included in this repository. Place the following files in `data/`:

| File | Content |
|---|---|
| `X_train.h5` | 4,400 windows of 90 s × 8 signals at 100 Hz (columns: sample index, subject index, then 8 × 9,000 measurements) |
| `y_train.csv` | Binary per-second labels (90 columns per window) |
| `X_train.csv` | Window identifiers (subjects / nights) |

The 8 signals: abdominal belt, airflow, PPG, thoracic belt, snoring indicator, SpO2, C4-A1, O2-A1.
The dataset contains 21 subjects over 44 nights. A different folder can be set with the `APNEE_DATA_DIR` environment variable.

## Notebook contents (`projet_apnee.ipynb`)

1. **Exploratory analysis**: event durations and gaps, sensor quality (saturation, constant values, invalid SpO2), normal vs. apnea comparison, cross-correlations computed with FFT.
2. **Validation**: subject-wise `GroupKFold` to avoid data leakage (several windows per subject and per night).
3. **Normalization**: robust scaling (median / IQR), then a per-subject variant.
4. **Models** (Keras / TensorFlow): wide 1D CNN, temporal CNN, CNN + Transformer, CNN on per-second statistics, reduced-resolution versions (CNN, GRU, Transformer).
5. **Metric**: event-level F1 (IoU threshold of 0.3), with decision threshold search.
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
