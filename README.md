# Heart_Disease_Prediction
Conclusion This heart disease prediction project demonstrates the critical role of domain-aware preprocessing in building clinically meaningful models. By carefully imputing missing values, encoding categorical features with clinical logic, and transforming skewed distributions, we ensured that the input data reflected real-world patient complexity—not just statistical convenience.

We evaluated four classification techniques:

| Model                 | Accuracy | F1 Score | Notes                                      |
|----------------------|----------|----------|--------------------------------------------|
| Logistic Regression  | 77.1%    | 0.73     | Strong baseline, interpretable             |
| Random Forest        | 73.2%    | 0.72     | Robust, handles feature interactions well  |
| SVM (RBF Kernel)     | 47.5%    | 0.39     | Struggled with multiclass imbalance        |
| K-Nearest Neighbors  | 51.4%    | 0.48     | Sensitive to feature scaling and noise     |

Logistic Regression emerged as the most balanced performer, offering high accuracy and interpretability. Random Forest followed closely, benefiting from ensemble learning but showing signs of overfitting on minority classes. SVM and KNN underperformed, likely due to class imbalance and sensitivity to feature scaling.
