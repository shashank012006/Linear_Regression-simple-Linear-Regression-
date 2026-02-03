# 💼 Salary Prediction using Simple Linear Regression

This project demonstrates the implementation of a **Simple Linear Regression** model using Python and scikit-learn to predict a person's **Salary based on Years of Experience**.

---

## 🧠 Problem Statement
To build a machine learning model that predicts salary using a single independent variable: **Years of Experience**.

---

## 📊 Dataset Description
The dataset contains two columns:

| Column Name       | Description |
|------------------|-------------|
| YearsExperience  | Number of years of work experience |
| Salary           | Salary corresponding to experience |

Sample data:

| YearsExperience | Salary |
|-----------------|--------|
| 1.2 | 39344 |
| 1.4 | 46206 |
| 1.6 | 37732 |
| 2.1 | 43526 |
| 2.3 | 39892 |

This dataset is suitable for **Simple Linear Regression** because it has:
- One independent variable (YearsExperience)
- One dependent variable (Salary)

---

## 🛠️ Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

---

## 📂 Project Structure

Linear-Regression-Project/
│
├── linear_regression.ipynb
├── dataset.csv
├── README.md
└── requirements.txt



---

## ⚙️ Steps Performed
1. Imported required Python libraries  
2. Loaded the dataset using Pandas  
3. Visualized the data using scatter plots  
4. Split the dataset into training and testing sets  
5. Built a Simple Linear Regression model using `LinearRegression()`  
6. Trained the model using `fit()`  
7. Predicted salary values using `predict()`  
8. Evaluated the model using MAE, MSE, and R² score  
9. Visualized the regression line and predictions  

---

## 📊 Model Evaluation Results
- **Mean Absolute Error (MAE):** 3867  
- **Mean Squared Error (MSE):** 25,774,164  
- **R² Score:** 0.94  

These results show that the model explains about **94% of the variance in salary**, indicating good prediction performance.

---

## 📈 Visualization
The project includes:
- Scatter plot of YearsExperience vs Salary  
- Regression line (best-fit line)  
- Actual vs Predicted salary comparison  

---

## 🚀 How to Run the Project

1. Clone the repository:
```bash
git clone https://github.com/your-username/Salary-Prediction-Linear-Regression.git


## 🚀 How to Run the Project

1. Clone the repository:
```bash
# git clone https://github.com/your-username/Linear-Regression-Project.git

2. Navigate to the project folder:
cd Linear-Regression-Project

3. Install required libraries:
pip install -r requirements.txt

4. Run the notebook:
jupyter notebook linear_regression.ipynb



# Linear_Regression-simple-Linear-Regression-
