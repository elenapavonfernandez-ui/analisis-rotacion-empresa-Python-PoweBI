# 📊 Employee Retention Analysis: ABC Corporation (End-to-End)

> **Team project** · Adalab Data Analytics Bootcamp

## 🏢 Project context
This project simulates a real consulting engagement for a client company based in the United States. The goal is to identify attrition patterns and provide **data-driven, actionable recommendations** to reduce talent loss.

The data model, metrics and Power BI dashboards are in English; the notebooks and the consulting report are in Spanish.

---

## 📂 Repository structure
The project is organized in modules to make it easy to audit and reproduce:

* **`CONSULTORÍA/`**: presentation slides and executive report with key actions for HR.
* **`EDA_LIMPIEZA_ANALISIS_SQL/`**:
    * `Fase_1_EDA.ipynb`: initial data exploration.
    * `Fase_2_limpieza_datos.ipynb`: cleaning and preprocessing of `hr_raw_data.csv`.
    * `Fase_3_analisis_descriptivo.ipynb`: in-depth descriptive analysis and static visualizations.
    * `Fase_4_codigo_sql.ipynb` & `Fase_4_bbdd_sql.sql`: database implementation in **MySQL**.
* **`VISUALIZACIÓN/`**: interactive Power BI dashboard (`.pbix`).
* **`images/`**: visual assets and screenshots.

---

## 🛠️ Tech stack
* **Analysis & cleaning:** Python (`pandas`, `numpy`, `matplotlib`, `seaborn`)
* **Database:** MySQL
* **Business Intelligence:** Power BI Desktop (DAX & Power Query)

---

## 💡 Key insights
The analysis revealed the critical points where the organization loses people:

* **⚠️ The "talent gap":** high performers with no stock options and more than 4 years without a promotion show a **31.82% attrition rate**.
* **📍 Commute distance:** commutes of 12 to 28 km significantly increase the likelihood of leaving.
* **🕒 Working hours:** part-time staff account for **62% of all departures**.
* **🎂 Age:** attrition peaks among employees aged 18–22, while stability is highest between 38 and 41.

---

## 🚀 Recommended next steps
1. **360º career plans**, especially for high-turnover roles such as *Sales Representatives* and *Human Resources*.
2. **Strategic incentives:** offer stock options (levels 1–2) to retain key talent.
3. **Location flexibility:** hybrid work models for employees who live far from the office.

---

## 👥 Consulting team
This project was developed by:

* **ARIANA CALDEIRA** | [GitHub](https://github.com/ariana-caldeira)
* **ELENA PAVÓN** | [GitHub](https://github.com/elenapavonfernandez-ui)
* **MARÍA GÓMEZ** | [GitHub](https://github.com/mariagmzm)
* **MICAELA LAFRATTA** | [GitHub](https://github.com/micaelalafratta)
* **NIEVES PÉREZ** | [GitHub](https://github.com/NievesPerez-Data)

---
> **Teacher's note:** "Data doesn't lie, but it only tells the truth if you ask the right questions." This project proves it.
