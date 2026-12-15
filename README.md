# CSCN8000 - Final Exam Part B

**Course:** Artificial Intelligence Algorithms and Mathematics  
**Name:** Zeynep Ozdemir

## Project Overview

In this project, I work with two datasets: California Housing and Heart Disease. I use machine learning to predict house values and deep learning to predict heart disease. I also perform exploratory data analysis (EDA), data preprocessing and model evaluation.

## Part A - Multiple Linear Regression

I use the California Housing dataset with `median_house_value` as the target column. I split the data into 80% training and 20% testing data and handle missing values using the median from the training data.

I train Random Forest and XGBoost models and compare their performance using R², MAE and RMSE. I save the actual and predicted values in `predictions_file.csv`.

### Results

| Model | R² | MAE | RMSE |
|---|---:|---:|---:|
| Random Forest | 0.8101 | 32,098.51 | 49,887.18 |
| XGBoost | 0.8168 | 32,538.78 | 48,992.00 |

Both models give similar results, but XGBoost performs slightly better based on R² and RMSE. Random Forest has a lower MAE.

## Part B - Deep Learning Neural Network

I use the Heart Disease dataset with `HeartDisease` as the target column. I remove 723 duplicate records, split the remaining 302 records into training and testing data, and scale the input features using StandardScaler.

I create a Sequential model with two hidden layers (32 and 16 neurons) using ReLU activation and one output neuron using sigmoid activation. I use the Adam optimizer, binary crossentropy loss, 50 epochs and a batch size of 16.

### Results

| Metric | Value |
|---|---:|
| Training accuracy | 95.83% |
| Validation accuracy | 87.76% |
| Testing accuracy | 75.41% |
| Testing loss | 0.7051 |
| Correct predictions | 46 out of 61 |
| Incorrect predictions | 15 out of 61 |

The difference between training and testing accuracy may indicate overfitting. More training data and different model settings could help improve the performance.

## Libraries and Tools

- Python, Jupyter Notebook and VS Code
- pandas, NumPy, Matplotlib and Seaborn
- scikit-learn, XGBoost and TensorFlow/Keras

## Project Structure

```text
CSCN8000-Final-Exam-Part-B/
├── data/
│   ├── CaliforniaHousing.csv
│   └── heart.csv
├── CSCN8000_Zeynep_Ozdemir_FinaExamPartB.ipynb
├── predictions_file.csv
├── requirements.txt
├── .gitignore
└── README.md
```

## How to Run

1. Clone the repository and open the project folder in VS Code.
2. Create and activate a virtual environment using PowerShell on Windows:

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

3. Install the required libraries:

   ```powershell
   python -m pip install -r requirements.txt
   ```

4. Make sure both datasets are in the `data` folder with the filenames shown above.
5. Open the Jupyter Notebook, select the `.venv` kernel and run all cells in order.
6. The notebook generates `predictions_file.csv` in the project folder.

## Conclusion

From both tasks, I realized again how important EDA and data preprocessing are. I also learned that high training accuracy does not always mean that a model performs well on unseen data. Comparing different evaluation metrics helps me understand the model performance better.

The results above are from the saved notebook. They may vary when the models are trained again.

This project was completed for the CSCN8000 final exam and is intended for educational purposes only.

