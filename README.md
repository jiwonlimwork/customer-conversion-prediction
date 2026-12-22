### Customer Conversion Prediction

Originally completed in 2025. Updated in December 2026.

This project compares classification models and decision thresholds for predicting non-conversion in digital marketing data. Of 8,000 observations, 988 are non-conversions.

#### Methodology

1. Applied categorical encoding and scaling within training folds.
2. Compared logistic regression, KNN and random forest using a stratified 80/20 split and three-fold cross-validation.
3. Evaluated class weighting and random oversampling. The original analysis explored SMOTE.
4. Selected the model by training average precision (AP) and the threshold by out-of-fold balanced accuracy.

Customer IDs, constant columns, demographic variables and ConversionRate were excluded. Feature timing is uncertain.

#### Results

The unweighted random forest was selected by training cross-validation AP (0.599). Test ROC-AUC was 0.802 and AP was 0.576, compared with the baseline AP of 0.124.

| Random forest | Cutoff 0.50 | Selected cutoff 0.19 |
| --- | ---: | ---: |
| Balanced accuracy | 0.565 | 0.749 |
| Non-conversion recall | 0.131 | 0.621 |
| Non-conversion precision | 0.963 | 0.414 |
| Accuracy | 0.892 | 0.844 |

![Model comparison](conversion_outputs/model_comparison.png)

Threshold adjustment increased recall at the cost of precision. Class weighting and oversampling did not improve training AP over the selected model.

#### Feature comparison

| Features | Test AP | ROC-AUC |
| --- | ---: | ---: |
| Context only | 0.274 | 0.703 |
| Context and engagement | 0.576 | 0.802 |

![Feature comparison](conversion_outputs/feature_sensitivity.png)

These are exploratory results from a previously studied dataset. Engagement timing and data provenance are uncertain. The findings do not establish causal effects or prospective performance. Scores are not calibrated probabilities.

#### Run the notebook

1. Open [customer_conversion_prediction.ipynb](customer_conversion_prediction.ipynb) in Jupyter or Colab.
2. Download [Predict Conversion in Digital Marketing Dataset](https://www.kaggle.com/datasets/rabieelkharoua/predict-conversion-in-digital-marketing-dataset) by Rabie El Kharoua on Kaggle. Place `digital_marketing_campaign_dataset.csv` beside the notebook.
3. Install dependencies from `requirements.txt` if needed and run all cells.

The raw dataset is not redistributed. The notebook generates the aggregate results and plots in `conversion_outputs/`.
