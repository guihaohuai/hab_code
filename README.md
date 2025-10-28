
# Project Name: A Multimodal MRI Habitat Atlas for Personalized Re\-hemorrhage Risk Prediction in Brainstem Cavernous Malformations

## Project Introduction:

This project is dedicated to constructing a multimodal MRI habitat atlas, focusing on predicting re-hemorrhage risk in brainstem cavernous malformations (BSCMs). These lesions, located in a region dense with critical neural structures, have a significantly increased risk of re-hemorrhage within a few years after the initial bleed. By integrating habitat biomarkers with clinical data, our project aims to develop a personalized risk assessment tool that accurately predicts the risk of re-hemorrhage within two years, precisely identifying high-risk lesions. This will provide strong support for clinical decision-making, helping to optimize treatment plans and avoid overtreatment.

## Features:

- Data cleaning and preprocessing

- Data visualization, including charts and graphs

- Data analysis, including statistical analysis, habitat map computation and plotting, and machine learning models

## Installation:

1. Clone the repository: `git clone https://github.com/guihaohuai/hab_code.git`

2. Install dependencies: pip install numpy pandas seaborn matplotlib scikit-learn xgboost SimpleITK radiomics

3. Launch Jupyter Notebook:：`jupyter notebook`

## Core Function Description：

1_model_med.get_model(name): 
- Description: Returns an instance of a machine learning model configured based on the input model name. Supports multiple algorithms (e.g., SVC, DT, LR).
- Usage: model = 1_model_med.get_model("SVC")

1_model_med.get_train_test(df, fold, seed)
- Description: Splits the dataset into training and testing sets, supporting 3-fold and 5-fold cross-validation.
- Usage: train_data, test_data = 1_model_med.get_train_test(df, fold=3, seed=42)

2_model_med.mannwhitneyu_test(df, target_name, alpha=0.05):
- Description: Performs the Mann-Whitney U test on the dataset to identify features with significant differences.
- Usage: significant_features = mannwhitneyu_test(df, target_name, alpha=0.05)

2_model_med.lasso_feature_selection(df, target_name, fold=3):
- Description: Uses Lasso regression for feature selection, determining the optimal regularization parameter and returning the selected features along with their coefficients.
- Usage: selected_features = lasso_feature_selection(df, target_name, fold=3)

2_model_med.rfe_feature_selection(df, target_name, n_features_to_select=16):
- Description: Selects important features using the Recursive Feature Elimination (RFE) method.
- Usage: selected_features = rfe_feature_selection(df, target_name, n_features_to_select=16)

4_get_hab1.func(code):
- Description: Processes the imaging data corresponding to the specified code, calculates and saves the habitat feature patches. In medical imaging analysis, these patches are used to capture local features of the lesion area, providing vital information for subsequent model training and prediction.
- Usage: func(code)

4_get_hab1.get_msi(code):
- Description: Extracts MSI features from the imaging data corresponding to the specified code.
- Usage: msi_features = get_msi(code)

7_get_hab3.ipynb
- Description: Displays the imaging data, mask, and habitat feature atlas from the specified paths. This function loads the imaging and mask data, normalizes it, and overlays the feature atlas on the mask for visualization. Unlike show_img in 6_get_hab2.ipynb, this version supports direct data loading from file paths and allows adjustment of the slice offset for convenient positioning.
- Usage: show_img(image_path, mask_path, hab_path, bs=0)

## Contribution Guidelines:

Contributions to this project are welcome. Please follow these steps:

1. Fork the repository
2. Create a new branch: `git checkout -b new-feature`
3. Commit your changes: `git commit -am 'Add new feature'`
4. Push to your branch: `git push origin new-feature`
5. Submit a Pull Request


## License Information:

This project is licensed under the MIT License.

## Contact Information:

- Project Maintainer: Haohuai Gui

- Email: guihaohuai@163.com


