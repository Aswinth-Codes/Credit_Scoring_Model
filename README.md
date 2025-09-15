# Credit Card Creditworthiness Prediction using Neural Networks

## 📌 Overview
This project uses the **Default of Credit Card Clients Dataset** (from Kaggle / UCI repository) to predict the **creditworthiness** of a customer.  
The model predicts whether a client will **default on their credit card payment in the next month**.  
- **0 = Creditworthy (no default likely)**  
- **1 = Not Creditworthy (default likely)**  

The model is built using **TensorFlow/Keras** and saved in `.keras` format for reuse.  
The final predictions are formatted for **Kaggle submission**.

---

## 📂 Project Structure
```
├── UCI_Credit_Card.csv        # Training dataset
├── kaggle_test.csv            # Test dataset for submission
├── credit_scoring_model.keras # Saved trained model
├── submission.csv             # Kaggle submission file
├── credit_scoring_nn.py       # Main training & evaluation script
└── README.md                  # Project documentation
```

---

## ⚙️ Requirements
- Python 3.8+
- Libraries:
  - pandas  
  - numpy  
  - scikit-learn  
  - matplotlib  
  - seaborn  
  - tensorflow / keras  

Install dependencies with:
```bash
pip install -r requirements.txt
```

---

## 🚀 How to Run

1. **Prepare Dataset**
   - Place `UCI_Credit_Card.csv` in the project folder.  
   - Place the Kaggle test file as `kaggle_test.csv`.  

2. **Train the Model**
   ```bash
   python credit_scoring_nn.py
   ```
   This will:
   - Load and preprocess data  
   - Train a neural network with **EarlyStopping**  
   - Evaluate performance (Accuracy, AUC, Confusion Matrix)  
   - Save the trained model as `credit_scoring_model.keras`  

3. **Generate Kaggle Submission**
   - The script automatically loads `kaggle_test.csv`  
   - Creates `submission.csv` with predictions in required format:  
     ```
     ID,Default
     1,0
     2,1
     3,0
     ...
     ```

---

## 📊 Model Details
- **Input Features:** Credit card client data (limit balance, payment history, bill amounts, etc.)  
- **Architecture:**  
  - Dense(64, relu) + Dropout(0.3)  
  - Dense(32, relu) + Dropout(0.2)  
  - Dense(1, sigmoid)  
- **Optimizer:** Adam  
- **Loss:** Binary Crossentropy  
- **Metrics:** Accuracy, AUC  

---

## 📈 Training Strategy
- Maximum **100 epochs** with **EarlyStopping** (patience=10).  
- Batch size = 128.  
- Prevents overfitting and ensures best validation performance.  

---

## ✅ Output Files
- **credit_scoring_model.keras** → Trained neural network model.  
- **submission.csv** → Predictions ready to upload on Kaggle.  

---

## 📝 Notes
- This model is a **creditworthiness predictor**:  
  - `0` → Creditworthy (no default risk)  
  - `1` → Not Creditworthy (likely default)  
- Adjust `epochs` and `batch_size` in `credit_scoring_nn.py` for experiments.  
- Reload the saved model anytime with:
  ```python
  from tensorflow import keras
  model = keras.models.load_model("credit_scoring_model.keras")
  ```
- Use `model.predict()` for new client data after applying the same scaling.
