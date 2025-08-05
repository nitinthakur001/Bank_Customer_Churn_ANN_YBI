# Bank Customer Churn Prediction Using ANN - YBI Internship

This project uses an Artificial Neural Network (ANN) to predict customer churn based on structured banking data. It was developed as part of the YBI Foundation Internship and demonstrates the application of deep learning for binary classification.

## 🎯 Objective
- Identify patterns that influence customer churn
- Build and train an ANN using TensorFlow and Keras
- Evaluate model performance using classification metrics

## 📊 Dataset
- 📁 Source: [YBI Foundation GitHub](https://github.com/ybifoundation/Dataset/main/Bank%20Churn%20Modelling.csv)
- 🔢 Records: 10,000+
- 🔤 Features: 11 including demographic, financial, and behavioral indicators

## 🛠️ Tools & Technologies
- Python (Pandas, NumPy, Seaborn, Matplotlib)
- Scikit-learn
- TensorFlow & Keras
- Google Colab

## 🧠 Workflow
1. Import and clean dataset
2. One-hot encode categorical features
3. Split into training and test sets
4. Scale features
5. Define ANN model architecture
6. Train model and evaluate with classification report

## 🧪 Evaluation Metrics
- Binary classification metrics: precision, recall, f1-score
- Example: ANN achieved ~85% accuracy in predicting churn outcomes

## 🔮 Future Improvements
- Add hyperparameter tuning with `GridSearchCV`
- Compare performance with other models (Random Forest, XGBoost)
- Deploy as a real-time churn prediction microservice

## 📄 License
MIT License
