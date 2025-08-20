# 🛠️ Titanic Missing Data Cleaner

## 📌 Project Overview
Most real-world datasets contain missing values that can affect the quality and reliability of analysis.  
This project is a **Python-based data cleaning tool** that identifies and fills missing values in a dataset using statistical techniques such as **Mean, Median, or Mode**.  

The project uses the **Titanic dataset** as an example but works with any CSV dataset provided by the user.  

---

## 🎯 Objectives
- Detect and visualize missing values in the dataset.  
- Fill missing values using statistical methods (**mean, median, mode**).  
- Clean both numeric and categorical columns.  
- Save the cleaned dataset as a new file for further analysis.  
- Provide additional visualizations (e.g., survival by gender) and an optional quick ML step (Logistic Regression).  

---

## 📂 Project Structure
```
titanic-missing-data-cleaner/
│── data/                   # Raw dataset (Titanic CSV)
│── outputs/                # Cleaned CSV + generated plots
│   ├── figures/            # Charts (missing values, survival analysis, confusion matrix)
│   └── model_report.txt    # ML classification report (if chosen)
│── src/                    # Source code
│   ├── main.py             # Entry point
│   ├── utils.py            # File handling and helper functions
│   ├── cleaner.py          # Missing value handling logic
│   ├── visualize.py        # Plots for missing data, survival, confusion matrix
│   └── model.py            # Optional ML model training & evaluation
│── requirements.txt        # Dependencies
│── README.md               # Project documentation
```

---

## ⚙️ Installation & Setup
1. **Clone the repository**  
   ```bash
   git clone <your_repo_link>
   cd titanic-missing-data-cleaner
   ```

2. **Create a virtual environment**  
   ```bash
   python -m venv .venv
   .venv\Scripts\activate    # (Windows)
   source .venv/bin/activate # (Linux/Mac)
   ```

3. **Install dependencies**  
   ```bash
   pip install -r requirements.txt
   ```

---

## ▶️ Usage
Run the project using:
```bash
python -m src.main
```

Steps:
1. Enter the CSV file path (e.g., `data/train.csv`).  
2. Choose a fill method: **mean**, **median**, or **mode**.  
3. Optionally, run Logistic Regression on the cleaned dataset (`Survived` as target).  
4. All outputs (CSV, plots, reports) are saved in the `outputs/` folder.  

---

## 📊 Features
✔ Accepts CSV input from the user  
✔ Identifies missing values using **pandas `isnull()`**  
✔ Fills missing values with **mean / median / mode** strategy  
✔ Handles **both numeric and categorical columns**  
✔ Exports cleaned dataset to CSV  
✔ Saves **before & after missing value plots**  
✔ Provides an **extra visualization (Survival by Gender)**  
✔ Optional **ML step**: Logistic Regression with confusion matrix  

---

## 📸 Sample Outputs
- **Missing Values Before Cleaning**
- **Missing Values After Cleaning**
- **Survival by Gender**
- **Confusion Matrix (optional ML step)**  

(All saved in `outputs/figures/`.)

---

## 📚 Technologies Used
- **Python**  
- **Pandas** – Data manipulation  
- **Matplotlib / Seaborn** – Data visualization  
- **Scikit-learn** – Machine learning (optional step)  

---

## ✅ Marking Rubric Coverage
- **Reading dataset using pandas** ✔  
- **Identifying missing values using `isnull()`** ✔  
- **Filling missing values using `fillna()` with mean/median/mode** ✔  
- **Exporting cleaned dataset to CSV** ✔  
- **Additional visualizations + ML step for bonus marks** ✔  

---

## 👨‍💻 Author
**Shubham Kumar**  
B.Sc. Computer Science & Data Analytics, IIT Patna  
shubham810kr@gmail.com