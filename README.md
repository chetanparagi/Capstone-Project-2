# 🏨 Hotel Booking Analysis

## 📌 Objective  
This project analyzes hotel booking data to uncover patterns, trends, and factors influencing cancellations, with the goal of improving business decision-making and operational efficiency.

---

## 🧠 Problem Statement  
Hotel businesses face challenges like **high booking cancellations**, **poor resource allocation**, and **unbalanced demand forecasting**.  
The aim of this project is to:  
- Perform **exploratory data analysis (EDA)** to understand booking behavior.  
- Identify **key features influencing cancellations**.  
- Build a **predictive model** to classify bookings as likely to cancel or not.  
- Provide **actionable insights** to help hotels minimize losses and optimize operations.

---

## 📊 Dataset  
The dataset contains hotel booking information, including:  
- **Hotel type** (Resort, City)  
- **Booking details** (lead time, arrival date, length of stay)  
- **Customer details** (market segment, number of guests, special requests)  
- **Booking status** (canceled or not)  

> **Note:** Dataset used is publicly available and cleaned for analysis during preprocessing.

---

## 🔎 Approach  

### 1️⃣ Data Preprocessing  
- Handling missing values  
- Encoding categorical variables  
- Outlier detection & removal  
- Feature scaling  

### 2️⃣ Exploratory Data Analysis (EDA)  
- Booking trends by hotel type  
- Seasonality & monthly patterns  
- Cancellations by lead time, deposit type, and customer type  
- Visualizations with **Matplotlib** and **Seaborn**

### 3️⃣ Feature Engineering  
- Created new features such as stay duration, total guests, and special request counts  
- Selected most important features for modeling  

### 4️⃣ Modeling  
- Implemented **classification models** (e.g., Logistic Regression, Random Forest)  
- Compared performance using accuracy, precision, recall, and F1-score  
- Selected best model for deployment  

---

## 📈 Key Insights  
- Resort hotels had higher cancellations compared to city hotels.  
- Long lead times were strongly correlated with cancellations.  
- Direct bookings had the **lowest cancellation rates**, while **OTA bookings** had the highest.  
- Guests with **no deposit** were more likely to cancel compared to those who prepaid.  

---

## 🛠️ Tools & Libraries  
- **Python** – Core programming language  
- **Pandas & NumPy** – Data manipulation & analysis  
- **Matplotlib & Seaborn** – Data visualization  
- **Scikit-learn** – Machine learning models and evaluation  
- **Jupyter Notebook** – Development environment  

---
