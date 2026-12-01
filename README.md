# Online Purchase Behavior

This project partially replicates the purchase-classification results of Sakar et al. (2019) and extends the analysis to ask how product-page browsing time, visitor type, and other session characteristics are associated with purchases. [Original study](https://doi.org/10.1007/s00521-018-3523-0)

## Data

Both notebooks use the UCI Online Shoppers Purchasing Intention Dataset (ID 468). It contains 12,330 sessions, 17 predictors, and a binary purchase outcome (`Revenue`). Of those sessions, 1,908 ended in a purchase (15.47%) and 10,422 did not. [UCI dataset and CSV download](https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset)

## Partial replication

[Notebook 01](notebooks/01_replication.ipynb) compares Random Forest, linear support vector machine (SVM), and radial basis function (RBF) SVM results against Tables 3 and 5 of the paper. It uses the original class distribution and averages accuracy, sensitivity, specificity, and F1 across 100 random 70/30 training and validation splits. Each model fits its preprocessing pipeline on the training data for the split.

| Model | Published accuracy | Replicated accuracy | Published F1 | Replicated F1 |
| --- | ---: | ---: | ---: | ---: |
| Random Forest | 89.51% | 89.99% | 0.5800 | 0.6066 |
| Linear SVM | 88.25% | 88.55% | 0.5200 | 0.5169 |
| RBF SVM | 86.14% | 89.40% | 0.5300 | 0.5864 |

Random Forest had the highest accuracy in both runs. Its replicated sensitivity was 50.07% and its specificity was 97.27%, showing how overall accuracy can obscure performance on purchasing sessions. The RBF SVM showed the largest accuracy difference from the paper and moved from third to second place. The notebook uses its own SVM tuning grid because the paper gives limited tuning details. The tuning subset can overlap with later validation splits.

## Statistical extension

[Notebook 02](notebooks/02_statistical_extension.ipynb) fits a baseline logistic regression using log-transformed product-page browsing time, `PageValues`, `BounceRates`, and `ExitRates`, with adjustment for visitor type, month, and weekend status. It also examines predictor correlations, fits a natural cubic spline for browsing time, tests a browsing-time-by-visitor-type interaction, and refits the baseline model with `PageValues` omitted.

- **Browsing duration.** The baseline model predicted a purchase probability of 4.56% at 5 minutes and 5.29% at 10 minutes, with other predictors held at their sample medians or most frequent categories.
- **Nonlinearity.** The natural spline improved in-sample fit, with an AIC of 7148.91 compared with 7204.91 for the baseline. The notebook uses an exploratory sensitivity check to examine the fitted curve near zero browsing time.
- **Visitor type.** Adding the duration-by-visitor-type interaction slightly reduced AIC to 7202.95. However, the joint likelihood-ratio test did not reach the conventional 5% significance level (p = 0.0508), suggesting limited overall evidence that the duration–purchase association differs across visitor types.
- **Page value.** Omitting `PageValues` increased AIC to 9277.84 and substantially changed the estimated association for `ExitRates`.

The extension estimates associations from observational, completed-session data.

## Final report

The full project report is available here:

[Final Project Report (PDF)](notebooks/Online_Purchase_Behavior_Final_Report.pdf)

The report presents the partial replication results, statistical modeling extensions, model comparisons, robustness checks, and limitations. The notebooks provide the complete Python code and reproducible analysis.

## Run the notebooks

Use Python 3.13 to match the saved runs. From the project root on macOS or Linux, run the following commands.

```bash
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cd notebooks
jupyter notebook
```

The notebooks were developed using Python 3.13.9. Compatible versions may also work, but have not been tested.

To use a local copy, place the UCI CSV at `data/online_shoppers_intention.csv` relative to the project root. Otherwise, the notebooks fetch dataset 468 over the internet through `ucimlrepo`.

Open each notebook and run all cells. For a quicker replication run, set `N_REPEATS = 5` in Notebook 01. The saved replication results use 100 splits.

## Saved outputs

| Analysis | Figures | Tables |
| --- | --- | --- |
| Replication | [Published and replicated performance](figures/replication_comparison.png) | Comparison and split summaries in [Notebook 01](notebooks/01_replication.ipynb) |
| Exploratory analysis | [Duration and visitor type](figures/eda_duration_and_visitor_type.png), [Predictor correlations](figures/predictor_correlation.png) | Descriptive tables in [Notebook 02](notebooks/02_statistical_extension.ipynb) |
| Statistical models | [Natural spline comparison](figures/natural_spline_comparison.png), [Duration by visitor type](figures/duration_visitor_interaction.png) | [Logistic coefficients and odds ratios](results/baseline_logistic_coefficients.csv), [Model comparison](results/model_comparison.csv), [PageValues sensitivity](results/pagevalues_sensitivity.csv) |

## References

Sakar, C. O., Polat, S. O., Katircioglu, M., & Kastro, Y. (2019). Real-time prediction of online shoppers' purchasing intention using multilayer perceptron and LSTM recurrent neural networks. *Neural Computing and Applications, 31*, 6893–6908. https://doi.org/10.1007/s00521-018-3523-0

Sakar, C., & Kastro, Y. (2018). *Online Shoppers Purchasing Intention Dataset*. UCI Machine Learning Repository. https://doi.org/10.24432/C5F88Q
