# Gradient-Boosting-From-Scratch  Full of Visualizations and Logic
"ML models implemented from scratch using NumPy and Pandas only"

# 🚀 Gradient Boosting from Scratch (Titanic Dataset)

## 📌 Introduction
This project implements **Gradient Boosting** from scratch in Python, applied on the **Titanic survival prediction dataset**.  
Instead of relying on libraries like XGBoost, LightGBM, or CatBoost, this repo demonstrates the **core math and logic** behind Gradient Boosting.

Gradient Boosting is an **ensemble method** that builds a strong predictive model by combining many **weak learners (decision trees)** in a sequential way.  
At each step, the model learns from the **residual errors** of the previous iteration and makes corrections.

---

## ⚙️ How Gradient Boosting Works
1. **Start with an initial prediction** (log-odds of survival in Titanic).  
2. **Compute residuals** (difference between actual and predicted values).  
3. **Fit a weak learner (decision tree)** on these residuals.  
4. **Compute leaf values (γ)** to minimize the loss function.  
5. **Update predictions** using the tree’s output.  
6. Repeat steps 2–5 for `M` iterations.  

Final prediction is obtained by converting the accumulated **log-odds** into **probability of survival**.

---

## 📊 Dataset
We use the famous **Titanic dataset** (`train.csv`):  
- **Features**: Pclass, Sex, Age, SibSp, Parch, Fare, Embarked  
- **Target**: Survived (0 = No, 1 = Yes)  

---

## 📘 Key Concepts
- **Loss Function**: Logistic loss for classification  
- **Residuals**:  
  #$$\[
  r_{im} = y_i - \hat{p}_i\]$$  
#- **Leaf Value (γ)**:  
  #$$\[\gamma_{jm} = \frac{\sum r_{im}}{\sum \hat{p}_i (1 - \hat{p}_i)}\]$$  
- **Model Update**:  
  #$$\[F_m(x) = F_{m-1}(x) + \eta \cdot \gamma_{jm}\]$$  

---

## 📈 Visualizations
This repo also includes plots to understand feature importance and the relationship between **Fare, Pclass, and Survival**:
- Feature importance (from residual-based splits)  
- Boxplots & violin plots of `Fare vs Survival` across passenger classes  

---

## 🛠️ Tech Stack
- **Python** (NumPy, Pandas, Matplotlib, Seaborn)  
- No external ML libraries used (pure scratch implementation).  

---

## 🔮 Why This Project?
- To deeply understand **how Gradient Boosting actually works** under the hood.  
- To demonstrate building a **machine learning model from scratch**.  
- To visualize and interpret how features like **Fare** and **Pclass** impact survival.  

---

## 📚 References
- Friedman, J.H. (2001). *Greedy Function Approximation: A Gradient Boosting Machine.*  
- He et al. (2019). *Gradient Boosting Machine: A Survey.*  
- Machine Learning Mastery: *Gentle Introduction to Gradient Boosting*  

---

## ✨ Future Work
- Extend to **multi-class classification**.  
- Implement **regularization (shrinkage, subsampling)**.  
- Compare with **XGBoost, ADABoost**.  

---

## 👨‍💻 Author
Built with ❤️ as part of my **Machine Learning journey** to understand algorithms from scratch.
