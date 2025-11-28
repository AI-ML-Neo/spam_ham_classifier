# 📌 Spam Classification — Naive Bayes vs AdaBoost

This project compares two machine learning algorithms — **Naive Bayes** and **AdaBoost** — for binary text classification using a **spam vs ham email dataset**.  
The objective is to evaluate which model performs better at identifying spam messages while minimizing misclassification of legitimate emails.

---

## 📂 Project Structure
| File / Folder | Description |
|--------------|-------------|
| `spam_classification_assignment.ipynb` | Jupyter Notebook containing preprocessing, model training, evaluation, and results |
| `dataset/` | Folder containing raw dataset (if available) |
| `README.md` | Project documentation |

---

## 🧠 Models Used
| Model | Description |
|-------|-------------|
| **Naive Bayes** | A probabilistic classifier based on Bayes theorem and feature independence assumption |
| **AdaBoost** | An ensemble boosting algorithm that combines multiple weak learners to improve performance |

---

## 🛠️ Methodology
1. **Text Preprocessing**
   - Lowercasing
   - Removing punctuation, numbers & stopwords
   - Tokenization
   - TF-IDF vectorization

2. **Model Training**
   - Train Naive Bayes classifier
   - Train AdaBoost classifier (Decision Stump as weak learner)

3. **Evaluation Metrics**
   - Accuracy
   - Precision
   - Recall
   - F1-Score
   - Confusion Matrix

---

## 📊 Results

| Metric | Naive Bayes | AdaBoost |
|--------|-------------|----------|
| **Accuracy** | 0.9668 | 0.9829 |
| **Precision (Spam)** | 1.00 | 0.98 |
| **Recall (Spam)** | 0.75 | 0.89 |
| **F1 Score (Spam)** | 0.86 | 0.93 |

### 🔍 Interpretation
- **Naive Bayes is highly precise (predicts spam correctly), but misses more spam emails.**
- **AdaBoost detects more spam while maintaining high precision — overall best performance.**

➡️ **AdaBoost outperforms Naive Bayes and is more suitable for real-world spam filtering.**

---

## ⚠️ Error Analysis
| Model | Observed Issues |
|-------|----------------|
| **Naive Bayes** | Misses spam messages that contain vocabulary similar to ham |
| **AdaBoost** | Occasionally misclassifies borderline messages as spam |

---

## 🚀 Possible Improvements
- Use **TF-IDF with bigrams/trigrams**
- Apply **SMOTE / Oversampling** to address dataset imbalance
- Hyperparameter tuning:
  - Naive Bayes → `alpha`
  - AdaBoost → `n_estimators`, `learning_rate`
- Try other models: SVM, Logistic Regression, XGBoost, LightGBM

---

## 📌 Conclusion
Although Naive Bayes delivers strong precision, its lower recall results in more spam going undetected.  
Given its higher overall performance, **AdaBoost is the recommended model for real-world spam classification applications.**

---
