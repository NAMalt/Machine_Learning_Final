## Setup

1. Create a Hugging Face account
2. Create a Read token under Settings -> Access Tokens

## Run

1. Open StudyChat_Experiment.ipynb in Jupyter.
2. In Section 2, paste your token into `HF_TOKEN = "hf_PASTE_YOUR_TOKEN_HERE"`.
3. Run all cells. Loading the data takes a minute or two the rest runs in under a minute.


## Outputs

- results_single_split.csv, fig1_train_vs_test.png: training vs. test R^2 for all 6 models on one split
- results_20_splits.csv, fig2_average_test_score.png: mean test R^2 and MAE over 20 splits
- results_wins.csv: how often adding prompt types beat grades only
- results_prompt_types.csv, fig4_feature_importance.png: what each model relied on
- fig3_predicted_vs_actual.png: predicted vs. actual exam averages

The random seeds are fixed (random_state=42 for the main split, 0–19 for the repeats), so results repeat on the same version of the dataset.
