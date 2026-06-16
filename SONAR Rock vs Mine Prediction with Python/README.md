# Sonar Rock vs Mine Prediction

A machine learning project that predicts whether an underwater object is a **rock** or a **mine** using sonar signal data. The project uses a Logistic Regression classifier trained on numeric sonar frequency-response features.

## Project Overview

Sonar systems send sound waves underwater and record the returning signal. Different objects reflect sonar signals in different ways. In this project, each data sample contains 60 sonar signal measurements, and the model learns patterns that help classify the object as either:

- `R` - Rock
- `M` - Mine

The goal of this project is to build a simple, explainable, and effective binary classification model for sonar object detection.

## Dataset

The dataset used in this project is stored in:

```text
Copy of sonar data.csv
```

Dataset summary:

| Item | Details |
| --- | --- |
| Total records | 208 |
| Total columns | 61 |
| Feature columns | 60 numeric sonar readings |
| Target column | Column 60 |
| Classes | Rock (`R`) and Mine (`M`) |
| Rock samples | 97 |
| Mine samples | 111 |
| Missing values | 0 |
| Duplicate rows | 0 |

The dataset does not contain column headers, so it is loaded with `header=None`.

## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- Jupyter Notebook / Google Colab

## Machine Learning Workflow

The notebook follows these main steps:

1. Import required Python libraries.
2. Load the sonar dataset using Pandas.
3. Explore the dataset shape, summary statistics, and class distribution.
4. Separate features and labels.
5. Split the dataset into training and testing sets.
6. Train a Logistic Regression model.
7. Evaluate model performance using accuracy score.
8. Build a small predictive system for new sonar input values.

## Model Details

| Component | Description |
| --- | --- |
| Algorithm | Logistic Regression |
| Problem type | Binary classification |
| Features | 60 sonar signal values |
| Target | Rock or Mine |
| Train-test split | 90% training, 10% testing |
| Stratification | Applied using target labels |
| Random state | 1 |

## Model Performance

The notebook reports the following accuracy scores:

| Dataset | Accuracy |
| --- | --- |
| Training data | 83.42% |
| Testing data | 76.19% |

These results show that the model can learn useful patterns from the sonar readings, though performance could be improved with additional preprocessing, model tuning, or comparison with other algorithms.

## Project Files

```text
.
|-- Copy of sonar data.csv
|-- project1.ipynb
`-- README.md
```

## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/your-username/your-repository-name.git
cd your-repository-name
```

### 2. Install required libraries

```bash
pip install numpy pandas scikit-learn notebook
```

### 3. Open the notebook

```bash
jupyter notebook project1.ipynb
```

You can also open the notebook in Google Colab.

### 4. Load the dataset

If you run the notebook locally, keep the CSV file in the same folder as the notebook and use:

```python
sonar_data = pd.read_csv("Copy of sonar data.csv", header=None)
```

If you run it in Google Colab, upload the CSV file first or update the file path according to your Colab environment.

## Predictive System

The notebook includes an example predictive system where 60 sonar readings are provided as input. The trained model predicts whether the object is a rock or a mine.

Example output:

```text
The object is a Mine
```

## Possible Improvements

- Apply feature scaling using `StandardScaler`.
- Compare Logistic Regression with other models such as SVM, Random Forest, KNN, or XGBoost.
- Use cross-validation for more reliable evaluation.
- Add a confusion matrix and classification report.
- Tune model hyperparameters.
- Save the trained model using `joblib` or `pickle`.
- Build a simple web app interface using Flask, Streamlit, or Gradio.

## Conclusion

This project demonstrates how machine learning can be used for sonar-based object classification. By training a Logistic Regression model on sonar signal data, the system can predict whether an underwater object is likely to be a rock or a mine.

## License

This project is intended for educational and academic use.
