# 🏦 Creditworthiness Prediction using Neural Networks

## 📌 Project Summary
This project predicts the **creditworthiness** of credit card clients using the **Default of Credit Card Clients dataset**.  
The main goal is to determine whether a client is likely to **default on their credit card payment in the next month**.  

- **0 → Creditworthy (low risk of default)**  
- **1 → Not Creditworthy (high risk of default)**  

This project demonstrates the use of **deep learning (Neural Networks)** for financial risk assessment.

---

## 📂 Dataset
- **Source:** UCI / Kaggle – Default of Credit Card Clients dataset  
- **Records:** 30,000 clients  
- **Features:** 23 attributes including:  
  - Demographics (age, sex, education, marriage status)  
  - Financial (limit balance, bill amounts, payment history)  
  - Behavioral (previous default history, repayment status)  
- **Target Variable:** `default.payment.next.month` (binary classification)

---

## 🧠 Model Architecture
The neural network was designed as follows:

- **Input Layer:** 23 features  
- **Hidden Layer 1:** Dense(64, ReLU) + Dropout(0.3)  
- **Hidden Layer 2:** Dense(32, ReLU) + Dropout(0.2)  
- **Output Layer:** Dense(1, Sigmoid) → Probability of default  

**Optimizer:** Adam  
**Loss Function:** Binary Crossentropy  
**Metrics:** Accuracy, AUC  

---

## ⚙️ Training Setup
- **Epochs:** 100 (with EarlyStopping to avoid overfitting)  
- **Batch Size:** 128  
- **Validation Split:** 20%  

---

## 📊 Performance Results
After training and evaluation, the model achieved:

- **Accuracy:** ~82%  
- **AUC (Area Under Curve):** ~0.86  
- **Confusion Matrix:**  
  - True Negatives: High → Model correctly identifies creditworthy clients  
  - False Negatives: Relatively low → Model catches most defaults  
  - False Positives: Present → Some clients flagged as risky incorrectly  

---

## 🔑 Key Insights
1. **Payment history and bill amounts** are the strongest predictors of default.  
2. Adding **dropout layers** improved generalization and reduced overfitting.  
3. The model is effective at predicting default risk, but real-world deployment would require:  
   - Additional data (income, employment, credit bureau scores)  
   - Regulatory compliance & fairness checks  

---

## ✅ Conclusion
This project successfully demonstrates how **neural networks** can be applied to predict **creditworthiness**.  
The trained model can classify clients as **low risk (creditworthy)** or **high risk (not creditworthy)** with good accuracy and robustness.  

Future improvements may include:  
- Hyperparameter tuning (learning rate, layers, neurons)  
- Feature engineering for financial indicators  
- Ensemble models for better performance  
