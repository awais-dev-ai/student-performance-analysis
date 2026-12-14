# 🎓 Student Performance Analysis

**PFAI Minor Assignment** – University Student Performance Analysis and ML Data Preparation System

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-3.0.2-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.10.8-11557C?logo=matplotlib&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.8.0-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Course](https://img.shields.io/badge/Course-PFAI-8A2BE2)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## 📌 Purpose

A university wants to understand students' academic progress and prepare their records
for future machine-learning applications. This project:

- analyses 20 student records (attendance, study hours, assignment / quiz / final marks),
- visualises performance with five different charts,
- interprets the results with evidence from the data,
- and prepares the dataset (features `X`, target `y`, train/test split) for a later
  pass/fail prediction model.

> **Note:** No ML model is trained in this assignment – it covers data analysis,
> visualisation and ML data preparation only.

## 📈 Key Results

- Average final marks: **72.45** (highest 95, lowest 48)
- **14 of 20** students passed (final marks ≥ 60) → `Pass` target: 14 × `1`, 6 × `0`
- Strong positive association between study hours and final marks (r ≈ **0.985**)
- All 8 students with attendance below 75% scored below the class average
- Train/test split: **15** training records and **5** testing records (`test_size=0.25`)

## ✨ Features

| Part | What it does |
|------|--------------|
| **Part 1 – Dataset & basic analysis** | Builds a 20-row Pandas DataFrame, shows the full dataset + first 5 records, average / highest / lowest final marks, shape, columns, data types and missing values |
| **Part 2 – Visualisation** | Line chart (green dashed, `o` markers), vertical bar chart (sky-blue, width 0.6, value labels), horizontal attendance bars (orange, X-grid), scatter plot (red, `s=100`), histogram (5 bins, purple, black edges) |
| **Part 3 – Interpretation** | Top / lowest students, attendance below 75%, study-hours relationship (correlation ≠ causation), busiest marks range, overall observations |
| **Part 4 – ML preparation** | `Pass` column (final marks ≥ 60 → 1), 4 input features, target variable, `X` and `y` |
| **Part 5 – Train/test split** | `train_test_split(test_size=0.25, random_state=42)` → `X_train`, `X_test`, `y_train`, `y_test` with size and row-match verification |

## 📊 Dataset

`students_dataset.csv` – 20 records with the columns:

| Column | Description |
|--------|-------------|
| `Student_ID` | Unique student ID (ST001–ST020) |
| `Student_Name` | Student name |
| `Attendance` | Attendance percentage |
| `Study_Hours` | Daily study hours |
| `Assignment_Marks` | Assignment marks (out of 100) |
| `Quiz_Marks` | Quiz marks (out of 100) |
| `Final_Marks` | Final exam marks (out of 100) |

## 📁 Project Structure

```
Student_Performance_Analysis/
├── notebook/
│   └── Student_Performance_Analysis.ipynb   # Main notebook (Parts 1-5)
├── dataset/
│   └── students_dataset.csv                 # Exported dataset (20 students)
├── assets/
│   ├── graphs/                              # Charts saved by the notebook
│   │   ├── 01_line_chart_final_marks.png
│   │   ├── 02_bar_chart_final_marks.png
│   │   ├── 03_horizontal_attendance.png
│   │   ├── 04_scatter_study_hours.png
│   │   └── 05_histogram_final_marks.png
│   └── screenshots/                         # Code + output evidence and window captures
├── docs/
│   └── PFAI_Minor_Assignment_Report.docx     # Full assignment report
├── requirements.txt                         # Pinned dependencies
├── README.md
└── .gitignore
```

## 🛠 Tools & Libraries

- Python 3.12
- Pandas – data handling
- Matplotlib – visualisation
- Scikit-learn – `train_test_split`
- Jupyter Notebook / VS Code

## ▶️ How to Run

```bash
# 1. Clone the repository
git clone https://github.com/awais-dev-ai/student-performance-analysis.git
cd student-performance-analysis

# 2. Create and activate a virtual environment
python -m venv .venv
.venv\Scripts\activate        # Windows
# source .venv/bin/activate   # macOS / Linux

# 3. Install the dependencies
pip install -r requirements.txt

# 4. Open the notebook and run all cells
jupyter notebook notebook/Student_Performance_Analysis.ipynb
```

The notebook recreates `dataset/students_dataset.csv` and all five charts in
`assets/graphs/` when run from top to bottom.

## 👤 Author

**Awais Ahmad** – ID 17007, Section I  
Course: Programming Fundamentals for Artificial Intelligence (PFAI)  
Instructor: Ma'am Mallika Azam

🔗 Repository: <https://github.com/awais-dev-ai/student-performance-analysis>
