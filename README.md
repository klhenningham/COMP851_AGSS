# AGSS Implementation Using Apache Spark

This project recreates the AGSS oversampling method using Apache Spark and evaluates its performance on the Kaggle Credit Card Fraud Detection dataset.

Experiments include comparison of oversampling methods (ROS, SMOTE, ADASYN and AGSS), 10×2 nested cross-validation,
and runtime and performance comparison between Spark MLlib and scikit-learn.

## Running

1. Open the Jupyter notebook.
2. Run cells in order.
3. Set `QUICK = True` for smaller test runs or `False` for full experiments.

Results are saved in the `results/` directory.

**Dataset:** [Credit Card Fraud Detection – Kaggle](<https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud>)
