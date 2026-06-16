# Tree Sterility Event Prediction Using Machine Learning

This repository contains a CSE422 Artificial Intelligence lab project focused on predicting binary tree sterility event outcomes using ecological, soil, mycorrhizal, and plant-related features. The project compares multiple supervised machine learning models and one unsupervised clustering approach to identify the most effective method for predicting the `Event` target variable.

## Project Summary

Tree growth, survival, sterility, and related ecological events can be influenced by many biological and environmental factors. This project uses a tree sterility dataset to build and evaluate machine learning models that classify whether a tree-related observation belongs to `Event = 0` or `Event = 1`.

The project includes exploratory data analysis, preprocessing, feature encoding, scaling, train-test splitting, supervised classification, unsupervised clustering, model comparison, confusion matrix analysis, and ROC-AUC evaluation.

## Repository Contents

```text
cse422 project final report.pdf
cse422_project final.ipynb
Tree_Sterility_Dataset.csv
README.md
```

## Dataset

The dataset contains ecological and biological observations related to tree sterility and plant-soil interaction.

| Property | Value |
|---|---:|
| Total rows | 2,783 |
| Total columns | 24 |
| Target variable | `Event` |
| Problem type | Binary classification |
| Classes | `0` and `1` |
| Numerical features before preprocessing | 12 |
| Categorical features before preprocessing | 12 |
| Final input features after preprocessing | 19 |

### Main Feature Groups

- Tree and plot information: `Plot`, `Subplot`, `Species`
- Light condition: `Light_ISF`, `Light_Cat`
- Soil and sterility information: `Soil`, `Sterile`, `Conspecific`
- Mycorrhizal association: `Myco`, `SoilMyco`, `AMF`, `EMF`
- Chemical and biological measurements: `Phenolics`, `Lignin`, `NSC`
- Time-related measurements: `Census`, `Time`
- Target variable: `Event`

## Exploratory Data Analysis

The notebook performs EDA to understand the dataset structure, missing values, feature distributions, correlations, and class balance. The analysis includes:

- Dataset shape and feature type identification
- Descriptive statistics for numerical and categorical columns
- Missing value inspection
- Histogram and density plots
- Boxplots for numerical attributes
- Correlation heatmap
- Target class distribution analysis

The target variable is not perfectly balanced. After removing the missing target value, the dataset contains 1,587 samples for `Event = 1` and 1,195 samples for `Event = 0`.

## Data Preprocessing

The following preprocessing steps were applied before model training:

1. Removed rows with missing `Event` values.
2. Dropped irrelevant or high-missing columns: `No`, `Harvest`, `Alive`, and `PlantDate`.
3. Separated input features `X` and target variable `y`.
4. Filled missing numerical values using the median.
5. Filled missing categorical values using the mode.
6. Encoded categorical variables using `LabelEncoder`.
7. Scaled all features using `StandardScaler`.
8. Split the dataset into training and testing sets using an 80:20 stratified split.

## Train-Test Split

| Subset | Shape |
|---|---:|
| Training data | 2,225 rows x 19 features |
| Testing data | 557 rows x 19 features |

Stratified sampling was used to preserve the class ratio in both training and testing sets.

## Models Used

### Supervised Learning Models

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Naive Bayes
- Neural Network / MLP

### Unsupervised Learning Model

- K-Means Clustering with `k = 2`

K-Means was also visualized using PCA projection and evaluated against the true labels using Adjusted Rand Index and Homogeneity Score.

## Model Performance

| Model | Accuracy | Precision | Recall | AUC |
|---|---:|---:|---:|---:|
| Logistic Regression | 0.7828 | 0.7878 | 0.7828 | 0.8098 |
| KNN | 0.8887 | 0.8899 | 0.8887 | 0.9406 |
| Decision Tree | 0.9587 | 0.9590 | 0.9587 | 0.9592 |
| Naive Bayes | 0.7917 | 0.7990 | 0.7917 | 0.9080 |
| Neural Network | 0.9390 | 0.9390 | 0.9390 | 0.9863 |

## Best Model

The Decision Tree model achieved the highest accuracy, precision, and recall, making it the best-performing supervised model based on the main evaluation metric used in this project.

```text
Best Model: Decision Tree
Accuracy: 0.9587
AUC Score: 0.9592
```

Although Decision Tree performed best by accuracy, the Neural Network achieved the highest AUC score:

```text
Neural Network AUC: 0.9863
```

## K-Means Clustering Result

K-Means was applied as an unsupervised comparison method. Since it does not use the target labels during training, its performance was lower than the supervised models.

| Metric | Score |
|---|---:|
| Adjusted Rand Index | 0.3661 |
| Homogeneity Score | 0.2831 |

## Technologies Used

- Python
- Jupyter Notebook / Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Installation

Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn notebook
```

## How to Run the Project

Clone the repository:

```bash
git clone https://github.com/your-username/your-repository-name.git
```

Go inside the project folder:

```bash
cd your-repository-name
```

Open the notebook:

```bash
jupyter notebook "cse422_project final.ipynb"
```

Then run the notebook cells from top to bottom. Make sure `Tree_Sterility_Dataset.csv` is available in the same project folder or update the dataset path in the notebook.

## Workflow

1. Load the dataset.
2. Inspect data shape, feature types, and missing values.
3. Perform EDA using plots and descriptive statistics.
4. Clean the dataset and remove unnecessary columns.
5. Impute missing values.
6. Encode categorical features.
7. Scale all input features.
8. Split the dataset into training and testing sets.
9. Train multiple supervised machine learning models.
10. Apply K-Means clustering as an unsupervised comparison.
11. Evaluate models using accuracy, precision, recall, AUC, confusion matrices, and ROC curves.
12. Select the best model based on performance.

## Key Findings

- Supervised learning models performed better than unsupervised clustering because the dataset contains labeled target values.
- Decision Tree achieved the best overall classification performance based on accuracy.
- Neural Network achieved the strongest class-separation ability based on AUC.
- Features such as species, light category, soil condition, mycorrhizal association, phenolics, lignin, NSC, census, and time provide useful information for predicting the `Event` outcome.

## Future Improvements

- Use one-hot encoding instead of label encoding for nominal categorical variables.
- Add hyperparameter tuning using GridSearchCV or RandomizedSearchCV.
- Apply cross-validation for more reliable model comparison.
- Save the best trained model using `joblib` or `pickle`.
- Add feature importance analysis for interpretability.
- Build a simple web interface for making predictions from new observations.
- Improve the class balance analysis and include additional evaluation metrics such as F1-score.

## Contributors

- Saiful Islam - ID: 23201402
- Priom Halder - ID: 23201528

## Course Information

```text
Course: CSE422 - Artificial Intelligence
Section: 06
Group: 20
Project Type: Lab Project
```

## License

This project is prepared for academic and educational purposes. Add an open-source license such as MIT if you plan to make the repository public.
