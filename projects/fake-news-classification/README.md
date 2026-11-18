# Fake News Classification

An individual academic machine learning project by **Emir Zakaria**, developed for **COMP6830001 - Machine Learning**. The notebook processes news headlines and article text, compares two classifiers, and saves the selected scikit-learn pipeline for inference.

## Workflow

1. Load `Fake.csv` and `True.csv`, assign labels, combine, and shuffle the records.
2. Combine title and article text; remove exact duplicate content, URLs, nonletter characters, extra whitespace, and empty content.
3. Create a stratified 80/20 train-test split with `random_state=42`.
4. Fit TF-IDF features and a classifier inside each scikit-learn `Pipeline`.
5. Compare Logistic Regression and Random Forest using accuracy, classification reports, and confusion matrices.
6. Save the selected pipeline and a comparison table, reload the model, and demonstrate predictions.

**Tools:** Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn, joblib, and Jupyter. The original experiment ran in Google Colab; this version uses local data paths.

## Recorded results

The notebook retains outputs from the original experiment. **These results have not been rerun or independently reproduced for this repository version.** Dataset loading and environment metadata were adapted for local use; preprocessing and model settings were preserved.

- Raw records: **44,898** (23,481 fake and 21,417 true).
- Records after preprocessing: **39,100**.
- Training set: **31,280**; test set: **7,820**.
- TF-IDF: up to **5,000** features, unigrams and bigrams, English stop words.

| Model | Settings | Recorded test accuracy |
| --- | --- | ---: |
| Logistic Regression | `max_iter=1000`, `random_state=42` | 98.89% |
| Random Forest | 100 trees, `random_state=42`, `n_jobs=-1` | 99.62% |

Random Forest was selected using accuracy on this same test split. This score describes the recorded dataset experiment; it does not demonstrate general reliability on unseen news sources or factual verification.

## Dataset

**The dataset is not included.** The supplied notebook identifies its input only as `Fake.csv` and `True.csv` in a local ZIP archive. It does not document the original source URL or license. Obtain an authorized copy and verify its provenance and reuse terms before distributing it. No dataset source or license is inferred here.

To run all existing exploration cells, both CSVs must contain `title`, `text`, `subject`, and `date`. The notebook assigns label `0` to records in `Fake.csv` and label `1` to records in `True.csv`.

Place the files in this project directory as:

```text
data/
  Fake.csv
  True.csv
```

Alternatively, place a ZIP at `data/dataset.zip`, or change `DATASET_ZIP` in the configuration cell. The archive must contain exactly one `Fake.csv` and one `True.csv`; nested folders are supported. Existing local CSVs take precedence over the ZIP. ZIP members are read directly without extraction.

## Run locally

Start from the repository root:

```powershell
cd projects/fake-news-classification
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe -m jupyter lab fake_news_pipeline_aol.ipynb
```

On macOS/Linux, use `.venv/bin/python` instead of `.venv\Scripts\python.exe`. Start Jupyter from this project directory so that relative `data/` and `models/` paths resolve correctly. Supply the dataset, then run the notebook cells from top to bottom.

Dependencies are intentionally **unpinned** because the original notebook did not record package versions. Installing the listed packages is not a guarantee of bit-for-bit reproduction; record the versions used when rerunning the experiment. Random Forest training time depends on the machine.

The run writes `models/best_fake_news_model.pkl` and `models/model_comparison.csv`. The dataset, generated models, virtual environment, and notebook checkpoints are excluded by `.gitignore`.

## Evaluation limits and future work

- **Model selection reuses the test set.** There is no separate validation set, cross-validation, or untouched final test. Add validation for selection and reserve an independent test set for reporting.
- **Duplicate handling precedes text cleaning.** Duplicate normalized text and near duplicates across the split are not checked. Audit these before drawing stronger conclusions from the score.
- **Possible source/style shortcuts.** Saved examples include source markers such as Reuters. No external, chronological, or source-disjoint evaluation is provided.
- **Preprocessing is partly outside the saved model.** The joblib artifact contains TF-IDF and the classifier; inference must apply the same `clean_text` function, as `predict_news` does.
- **Missing-value handling is limited.** Title and body are converted to strings before `dropna`; this would not reliably remove missing source fields. The saved exploration reported zero missing values.
- **No deployment is implemented.** This is a notebook-based classification workflow with model persistence. A web API, container, monitoring, and production MLOps infrastructure are future work.

## Publication preparation

The local version removes Google Drive mounting, private Drive paths, Colab-specific identifiers, and irrelevant runtime logs. Original plots, evaluation results, data exploration outputs, and prediction examples are retained as historical evidence. Model training was not executed while preparing these files.
