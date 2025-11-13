# AI Development Workflow Assignment

**Course:** AI for Software Engineering
**Assignment:** Understanding the AI Development Workflow

## 📌 Project Overview
This repository contains the submission for the Week 4 Assignment. It demonstrates the end-to-end workflow of building an AI solution, focusing on two scenarios:
1.  **Hypothetical:** Predicting Student Dropout Rates.
2.  **Case Study:** Predicting Hospital Readmission Risk within 30 days.

## 📂 Repository Contents

* **`ASSIGNMENT_REPORT.txt`**: The complete written report covering:
    * Problem Definition & KPIs.
    * Data Strategy & Ethical Considerations (HIPAA/Bias).
    * Model Development Choices (Logistic Regression vs Random Forest).
    * Deployment Strategy.
* **`model_simulation.py`**: A Python script that simulates the Model Development phase for the Hospital Readmission case study. It calculates:
    * Confusion Matrix
    * Precision & Recall Scores

## 🚀 How to Run the Code

To verify the model metrics used in the report:

1.  **Install dependencies:**
    ```bash
    pip install scikit-learn
    ```

2.  **Run the simulation:**
    ```bash
    python model_simulation.py
    ```

## 📊 Key Results (Simulated)
* **Precision:** ~71% (Minimizing false alarms for doctors)
* **Recall:** ~62% (Identifying the majority of at-risk patients)

---
*Submitted by [Your Name]*
