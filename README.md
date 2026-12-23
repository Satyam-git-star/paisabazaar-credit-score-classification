# Paisabazaar Credit Score Classification

Individual internship project. The notebook compares machine-learning models that classify recorded credit-score categories (**Poor**, **Standard**, or **Good**). It is not a fraud or loan-default detector.

## View the project

Open [the notebook](Paisabazaar_Credit_Score_Classification.ipynb) on GitHub to browse the code, charts, and saved results. You do not need Python or the original dataset to review the saved output. GitHub displays the notebook but does not run it.

## Main result

The randomized tree ensemble reached **64.9% accuracy** and **0.644 macro F1** on records from 2,500 unseen customers. The majority baseline reached **0.231 macro F1**. Macro F1 fell to **0.585** on a later-month stress check. These results are a benchmark, not a recommendation for lending decisions.

## Run locally (with authorized access to the dataset)

1. Install Python 3.10 or newer and open a terminal in the project folder.
2. Run `python -m pip install -r requirements.txt` and then `python -m jupyterlab`.
3. Place the internship-provided `dataset-2.csv` next to the notebook or set `DATA_PATH` in the first code cell. Open the notebook and select **Run → Run All Cells**.

## Data privacy

The original CSV is **not included** because it contains personal identifiers and customer financial records. Do not upload it to GitHub, including via the web upload screen. The included `.gitignore` helps prevent accidentally committing CSVs with Git, but does not protect manual website uploads. If an evaluator needs the data, ask for the internship's approved dataset or secure sharing process. Clear the pair plot output before uploading a locally rerun copy; it displays individual observations.
