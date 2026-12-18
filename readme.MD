# 🚢 Titanic Dataset Analysis & Visualization

## 📌 Project Overview
This project performs Exploratory Data Analysis (EDA) on the Titanic dataset using Python. It analyzes passenger information, handles missing values, calculates statistical summaries, and visualizes survival patterns using different data visualization techniques.

The main objective is to understand how factors such as gender, passenger class, and age influenced passenger survival.

## 🎯 Project Objectives
- Load the Titanic dataset from GitHub.
- Explore the first five rows of the dataset.
- Identify missing values.
- Handle missing values using median and mode.
- Generate statistical summaries.
- Analyze passenger survival rates.
- Visualize data using Matplotlib and Seaborn.

## 🛠️ Technologies Used
- **Python** – Programming language.
- **Pandas** – Data manipulation and analysis.
- **Matplotlib** – Data visualization.
- **Seaborn** – Statistical data visualization.

## 📂 Dataset Information

**Dataset:** Titanic Dataset

**Source:** [Titanic Dataset – GitHub](https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv)

The dataset contains passenger information, including:

- Passenger ID
- Passenger Class
- Name
- Gender
- Age
- Number of Siblings/Spouses
- Number of Parents/Children
- Ticket Fare
- Cabin
- Embarked Location
- Survival Status

## ⚙️ Data Preprocessing

The following preprocessing operations are performed:

1. **Missing Values Analysis:** Identifies missing values in each column.
2. **Age Handling:** Replaces missing age values with the median age.
3. **Embarked Handling:** Replaces missing embarked values with the most frequent value (mode).
4. **Survival Label:** Converts numerical survival values into readable labels:
   - 0 = Did Not Survive
   - 1 = Survived

## 📊 Data Visualization

The project generates five visualizations:

### 1. Overall Passenger Survival Count
Displays the total number of passengers who survived and did not survive.

### 2. Survival Rate by Gender
Compares survival rates between male and female passengers.

### 3. Survival Rate by Passenger Class
Analyzes survival rates across first, second, and third-class passengers.

### 4. Age Distribution vs Survival Status
Displays the age distribution of passengers based on their survival status.

### 5. Survival Rate by Class and Gender
Compares survival rates based on both passenger class and gender.

## 📦 Required Libraries

Install the required libraries using:

```bash
pip install pandas matplotlib seaborn
```

## ▶️ How to Run the Project

1. Clone or download this repository.
2. Open the project folder in VS Code.
3. Install the required libraries.
4. Run the Python file:

```bash
python main.py
```

5. The program will load the Titanic dataset, perform analysis, and display visualizations.

## 📁 Project Structure

```text
Titanic-Dataset-Analysis/
│
├── main.py
├── README.md
└── requirements.txt
```

## 📈 Key Learning Outcomes

- Understanding Exploratory Data Analysis (EDA).
- Working with real-world datasets.
- Handling missing data.
- Performing statistical analysis.
- Creating different types of visualizations.
- Understanding relationships between variables.

## 👨‍💻 Author

**Param**

Python | Data Analysis | Data Visualization

---

⭐ If you find this project useful, don't forget to give it a star on GitHub!