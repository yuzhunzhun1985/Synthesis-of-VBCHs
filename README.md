# Synthesis-of-VBCHs
This project consists of three components: molecular clustering based on K-Means, model evaluation via LOO cross-validation, and independent test set evaluation with out-of-sample prediction.

## Dependencies

Python 3.8+, with packages pandas, numpy, scikit-learn, matplotlib, openpyxl; RDKit is recommended to be installed via Conda.

## Data requirements

The Excel file for clustering must contain a SMILES column. For supervised learning, a Mordred descriptor matrix and a label file with a Label column are required. Feature column names and order must be consistent across the training set, test set and out-of-sample dataset. Labels are binary (0/1).

## Workflow

**clustering_kmeans.py**: Converts SMILES strings to 1024-bit ECFP fingerprints. Computes WCSS for K ranging from 1 to 49 and plots an elbow plot. Prompts the user to input the number of clusters, then exports clustering results in Excel format, including Cluster_labels and distances.

**loo_cross_validation.py**: Leave-one-out cross-validation. Within each fold, SelectKBest with mutual information is applied on the training split to select 200 features. A Gradient Boosting model is trained, and Balanced Accuracy, MCC and Specificity are reported.

**test_set_evaluation.py**: Fits feature selection on the training set and evaluates performance on the held-out independent test set, outputting the same metrics as above.

**out_of_sample_prediction.py**: Generates Predicted_Label  for unlabeled samples.
