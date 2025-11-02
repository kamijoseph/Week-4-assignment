
# 1. Theory
Q1
How AI-driven code generation tools (e.g., GitHub Copilot) reduce development time


They autocomplete entire functions or boilerplate code, lowering time spent on repetitive tasks.


They provide relevant code suggestions based on context, reducing lookup time for syntax, APIs, and patterns.


They act as an instant "pair programmer," enabling faster prototyping and refactoring.


They reduce cognitive load by handling routine implementation details, letting developers focus on architecture and logic.


Limitations


They can generate syntactically correct but logically wrong code, requiring manual validation.


They often lack full understanding of business logic, security constraints, or non-functional requirements.


They may introduce licensing or plagiarism risks due to training on public code.


They struggle with highly domain-specific code where no similar patterns exist in training data.


They cannot replace debugging, testing, or architectural decision-making.

Q2:
Supervised learning in automated bug detection relies on historical examples of code that has already been labeled as “buggy” or “clean.” A model is trained on these labeled samples, learns the patterns that commonly appear in faulty code, and then classifies new code segments accordingly. Its strength is accuracy—when enough high-quality labeled data exists, it can detect known bug patterns very reliably. The drawback is cost: labeling bugs requires expert intervention, version-control mining, and extensive curation. If the codebase evolves or new types of bugs emerge, the model must be retrained.

Unsupervised learning takes a different approach. It does not need labeled data. Instead, it learns the normal statistical structure of source code—using clustering, autoencoders, or embeddings of ASTs (Abstract Syntax Trees)—and flags anything that deviates from that learned structure. These outliers may represent bugs, security smells, or anti-patterns. Its advantage is flexibility: it can detect unknown bug types that have no prior label. But it tends to produce false positives because “unusual” code is not always incorrect, meaning humans still need to inspect flagged results. It also cannot provide explicit explanations like “this is a null pointer bug,” only “this code doesn’t look like the rest.”


Q3

Why bias mitigation is critical in AI-driven UX personalization

Personalization models often learn from historical UX data that reflects biased user behavior (e.g., gendered product recommendations, geographic profiling).

Bias can lead to exclusion, reduced accessibility, and discriminatory content delivery, lowering user trust.

Regulatory and ethical constraints (GDPR, AI Act, EEOC) require explainability and fairness in user-facing systems.

Biased personalization can create feedback loops—users only see what the model thinks they want, harming engagement diversity and product discovery.

2. Case Study Analysis

How AIOps improves software deployment efficiency
AIOps integrates machine learning into DevOps pipelines to automate monitoring, diagnostics, and decision-making during deployment. It reduces manual intervention and accelerates release velocity.

Example 1 — Automated Root-Cause Analysis
AIOps tools correlate logs, metrics, and traces to detect deployment failures and pinpoint the exact component causing performance degradation. This removes hours of manual log inspection.

Example 2 — Predictive Scaling & Rollbacks
AIOps models forecast resource spikes and automatically scale infrastructure before a deployment causes bottlenecks. Similarly, anomaly detection can trigger automated rollback without human approval, reducing downtime.

# 2. Practical project:
# 🧠 Streamlit Diabetes Prediction WebApp

🔗 **Live Demo**: [Click here to try the deployed app](https://diabetes-predictor.streamlit.app/)

---

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Built%20with-Streamlit-ff4b4b.svg)](https://streamlit.io/)
[![Model](https://img.shields.io/badge/Model-SVM%20Classifier-brightgreen.svg)](https://scikit-learn.org/)
[![License](https://img.shields.io/badge/License-MIT-lightgrey.svg)](LICENSE)

This project is an interactive **diabetes risk classification tool** built with **Streamlit** and powered by a trained **Support Vector Machine (SVM)** model. It enables users to simulate clinical scenarios by entering key medical indicators and obtain real-time predictions on diabetes presence.

The classifier is based on the **Pima Indians Diabetes Dataset** from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/Pima+Indians+Diabetes) and [Kaggle](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database), which includes diagnostic data such as glucose level, insulin, BMI, and more.

> ⚠️ **Disclaimer**: This application is for **educational and research purposes only**. It is **not intended as a diagnostic tool**. Always consult a licensed healthcare professional for medical diagnosis or treatment.

---

## 📁 Project Structure
```bash
diabetes_predictor/
│
├── app/
│   └── main.py
│
├── data/
│   └── diabetes.csv
│
├── notebook/
│   ├── diabetics_prediction.ipynb
│   ├── model.sav
│   └── scaler.sav
│
├── requirements.txt
└── README.md
````

## 🚀 Features

- 🎚️ **Interactive Sliders and Manual Inputs** for eight diabetes related medical features

- 🔍 **Hybrid Input Mode:** Use either sidebar sliders or text inputs

- 📈 **Real-Time** Prediction using SVM model

- 📊 **Probability Scores** per class (Diabetic / Not Diabetic)

- ⚠️ **Medical Disclaimer Message** for responsible and proper application

## ⚙️ Installation
### 🔐 Prerequisites
- Python ≥ 3.10

- Conda (recommended)

- Git

### 📦 Setup Guide
1. Clone this repository
```bash
git clone https://github.com/kamijoseph/diabetes_predictor.git
cd diabetes_predictor
```
2. Create a new Conda environment
```bash
conda create -n diabetes-predictor python=3.12
```
3. Activate the environment
```bash
conda activate diabetes-predictor
```
4. Install dependencies
```bash
conda install --file requirements.txt
```
5. Run streamlit application
```bash
cd app
streamlit run main.py
```

---

## 🙋‍♂️ Questions or Feedback?

Feel free to open an issue or reach out if you have suggestions, questions, or ideas to improve this project.
Built by @kamijoseph using Streamlit

---

### Built by [@kamijoseph](https://github.com/kamijoseph) using [Streamlit](https://streamlit.io/)
[![Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://breast-cancer-prediction-f3wtpgbjzvpvohqysgbefx.streamlit.app//)