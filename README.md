# HR-Data-Analysis 👨‍💼📊

## 📘 Overview
This project explores a **Human Resources (HR) dataset** to uncover insights related to employee demographics, experience, salary distribution, performance ratings, and employment patterns across multiple departments.

The analysis was conducted using **Python**, **Pandas**, **Matplotlib**, **Seaborn**, and **KaggleHub**, with a focus on meaningful HR insights that support workforce planning and decision-making.

---

## 🧩 Dataset Information
**Source:** [Kaggle – HR Data MNC](https://www.kaggle.com/datasets/rohitgrewal/hr-data-mnc)  
**Rows:** ~2,000,000  
**Columns:** 12  

**Main Features:**
- **Employee Info:** `employee_id`, `full_name`, `location`, `status`
- **Job Details:** `department`, `job_title`, `work_mode`, `hire_date`
- **Performance & Experience:** `performance_rating`, `experience_years`
- **Compensation:** `salary_inr`

---

## 🧹 Data Cleaning & Preparation
- Downloaded and loaded the dataset using the `kagglehub` library.
- Inspected data types and converted fields such as:
  - `experience_years` → float  
  - `salary_inr` → float  
  - `performance_rating` → float  
- Converted `hire_date` to `datetime` for time-based analysis.
- Identified and removed unnecessary columns (e.g., `unnamed_0` index column).
- The dataset required some cleaning due to formatting inconsistencies, but core fields were mostly intact.

---

## 📊 Visualizations & Insights
Below are some of the key visualizations and insights extracted during the analysis:

| Visualization | Description / Insight |
|---------------|------------------------|
| 👥 **Employee Count by Department** | Reveals which departments have the highest workforce representation (e.g., IT, HR, Finance). |
| 💰 **Salary Distribution** | Salary varies widely; salary growth generally correlates with experience. |
| 🕒 **Experience vs Salary (Scatter Plot)** | Clear upward trend — employees with more years of experience earn higher salaries. |
| ⭐ **Performance Rating Distribution** | Most employees fall between the mid-tier rating ranges; helps identify performance patterns. |
| 📍 **Work Mode Breakdown (Remote/Hybrid/On-site)** | Shows organizational preference and employee distribution across work modes. |
| 🗓️ **Hiring Trends Over Time** | Visualizes employee hiring peaks and dips throughout different periods. |

---

## 🪄 Tools & Libraries
- **Python**
- **Pandas**
- **Matplotlib**
- **Seaborn**
- **KaggleHub**
- **Jupyter Notebook**

---

## 📈 Key Insights
- **Experience is a strong predictor of salary**—employees with more years of experience consistently earn higher compensation.
- **Hybrid and On-site work modes** dominate the dataset, indicating limited remote roles across departments.
- **Performance ratings show a normal distribution**, suggesting a balanced evaluation system rather than skewing toward extremes.
- **Certain departments show higher salary ranges**, likely due to technical expertise or leadership roles (e.g., Engineering, IT).
- **Hiring activity fluctuates over time**, which can correlate with organizational expansion periods or market conditions.

---

## 🧠 Future Improvements
- Build a **salary prediction model** using linear regression or random forest.
- Create an **interactive HR dashboard** using Plotly, Streamlit, or Power BI.
- Add **employee attrition analysis** to understand resignation patterns.
- Analyze **salary gaps** across departments, locations, or job titles.
- Integrate **time-series forecasting** for hiring trend predictions.

---

## 🏁 Conclusion
This HR data analysis project provides a comprehensive look into **employee performance**, **experience**, **salary structure**, and **organizational distribution**.  
These insights can assist HR teams in **strategic planning**, **compensation management**, **workforce development**, and **policy improvements**.

---

## 🙌 Acknowledgments
This project is part of my data analysis journey.  
Special thanks to the data community and resources that made this analysis possible.

---

### 📂 Project Structure

├── HR_data_analysis.ipynb # Jupyter notebook with full HR analysis
├── HR_Data.csv # Dataset (downloaded via kagglehub)
├── README.md # Project documentation


---

### 📬 Connect with Me
If you’d like to discuss this project or collaborate:

- 💼 [LinkedIn](https://www.linkedin.com/in/mariam-yasser1-/)
