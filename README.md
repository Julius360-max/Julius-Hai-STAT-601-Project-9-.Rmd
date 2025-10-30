# STAT 601 – Week 9 Project

This repository contains my R Markdown (`.Rmd`) and rendered PDF file for Week 9 of STAT 601: Modern Applied Statistics I.  
The assignment focuses on **Multiple Linear Regression**, **log-transformed models**, **prediction intervals**, and **partial F-tests** to evaluate variable significance and overall model fit.

##  Contents
- **Julius Hai 601 Home_Week 9.9.Rmd** – R Markdown source file containing model setup, regression fitting, diagnostics, and interpretations.  
- **Julius Hai 601 Home_work 9.pdf** – Rendered PDF output with complete solutions, plots, and conclusions.

## 🧠 Topics Covered

### 1️⃣ Multiple Linear Regression Model
The **Multiple Linear Regression (MLR)** model examines the relationship between a dependent variable \( Y \) and several independent variables \( X_1, X_2, …, X_k \):  
\[
Y_i = \beta_0 + \beta_1 X_{1i} + \beta_2 X_{2i} + \dots + \beta_k X_{ki} + \varepsilon_i
\]  
Each coefficient represents the average change in \( Y \) for a one-unit change in the corresponding predictor, holding other variables constant.  
In this homework, predictors included *clot*, *prog*, *enz*, and *liv*.

---

### 2️⃣ Scatterplot Matrix and Linearity Check
A scatterplot matrix of all independent variables against the dependent variable was created, placing \( Y \) in the top-left corner.  
Visual inspection determined whether linear relationships existed between each predictor and the dependent variable.  
Linearity assessment guided whether transformations were needed for better model fit.

---

### 3️⃣ Model Fitting and Coefficient Interpretation
The MLR model was fitted using R (`lm()`), and estimated coefficients were reported with their signs and magnitudes.  
Each coefficient was interpreted in 1–2 sentences, explaining its practical meaning while holding other predictors constant.  
For instance, a positive β value indicates that as the predictor increases, the dependent variable tends to increase.

---

### 4️⃣ Prediction and Interval Estimation
Using the fitted regression function, predictions were generated for:
\[
clot = 3.2,\quad prog = 78,\quad enz = 120,\quad liv = 3
\]  
A 95% prediction interval was computed to quantify expected uncertainty.  
Interpretation clarified that the predicted value represents the estimated outcome for a new observation with those specific input conditions.

---

### 5️⃣ Residual Diagnostics and Normality (QQ Plot)
A QQ plot with a fitted QQ line was used to assess residual normality.  
- Points near the diagonal → normality assumption met.  
- Systematic deviations → possible skewness or kurtosis.  
This step verified whether model residuals satisfied regression assumptions.

---

### 6️⃣ Log-Transformed Regression Model
A log transformation of the dependent variable was applied to stabilize variance and improve model linearity.  
Coefficients from the log-model were extracted and interpreted, showing proportional rather than absolute changes.  
Comparing both models revealed which provided a more reliable and interpretable fit.

---

### 7️⃣ Model Comparison and Goodness of Fit
Goodness of fit was evaluated using **R²** and adjusted R² values.  
The model with a higher adjusted R² (and lower residual variance) was deemed superior.  
Model performance was also discussed in terms of interpretability and adherence to assumptions.

---

### 8️⃣ Partial F-Test for Variable Significance
A **partial F-test** assessed whether *enz* and *liv* were jointly significant after accounting for *clot* and *prog*.  

**Steps included:**  
- Defining full and reduced models.  
- Stating hypotheses:  
  - \( H_0\!:\!\beta_{enz} = \beta_{liv} = 0 \)  
  - \( H_a\!:\!\text{At least one } \beta \ne 0 \)  
- Computing the F-statistic and decision rule (α = 0.05).  
- Concluding whether the additional predictors contributed significantly.

---

##  Author
**Julius Hai**  
Graduate Student – South Dakota State University

