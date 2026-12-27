# India Air Quality Analysis (2025–2026)

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-4C72B0?style=for-the-badge)
![Google Colab](https://img.shields.io/badge/Google%20Colab-Notebook-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)

## 📌 Problem Statement & Objective
Air pollution is a major environmental and public health challenge across India. This project performs an end-to-end **Exploratory Data Analysis (EDA)** on Indian air quality data (`2025–2026`) combined with meteorological variables to:
- Identify the **top 10 most polluted and cleanest cities** across the country.
- Evaluate **state-level air quality rankings** and overall **AQI bucket distribution**.
- Analyze the contribution of individual **pollutants** (`PM2.5`, `PM10`, `NO2`, `SO2`, `CO`, `NH3`, `OZONE`) to AQI.
- Measure the **statistical correlation** between weather factors (**Temperature, Humidity, Wind Speed**) and AQI.

---

## 📊 Dataset Overview
- **Source:** [Kaggle — India Air Quality Dataset (2025–2026)](https://www.kaggle.com/datasets/yogeshm01/india-air-quality-dataset-20252026)
- **File Used:** `enriched_aqi_dataset.csv`
- **Key Features:**
  - **Geographic:** `country`, `state`, `city`, `station`, `latitude`, `longitude`
  - **Air Quality:** `pollutant_id`, `pollutant_min`, `pollutant_max`, `pollutant_avg`, `AQI`, `AQI_Bucket`
  - **Weather:** `Temperature_C`, `Humidity_%`, `Wind_Speed_kmh`

---

## 🛠️ Tech Stack & Methodology
- **Data Cleaning & Preprocessing:** Removed missing AQI records, standardized column names, and filtered valid numerical metrics using **Pandas** and **NumPy**.
- **Aggregation & Grouping:** Computed city-wise, state-wise, and pollutant-wise average AQI rankings.
- **Data Visualization:** Built comparative bar charts, distribution count plots, and correlation heatmaps using **Matplotlib** and **Seaborn**.

---

## 📈 Key Visualizations

### 1. Top 10 Most Polluted vs. Cleanest Cities
Compares average AQI levels across Indian cities to highlight pollution hotspots alongside the cleanest urban centers.
![Cleanest vs Polluted Cities](1_cleanest_vs_polluted_cities.png)

### 2. Overall AQI Bucket Distribution
Shows the distribution of readings across standard air quality categories (*Good, Satisfactory, Moderate, Poor, Very Poor, Severe*).
![AQI Bucket Distribution](2_aqi_bucket_distribution.png)

### 3. Top 10 Most Polluted States
Highlights the Indian states with the highest average AQI levels.
![Top Polluted States](3_top_polluted_states.png)

### 4. Pollutant-wise Average AQI
Evaluates how different air pollutants contribute to the overall AQI score.
![Pollutant Wise AQI](4_pollutant_wise_aqi.png)

### 5. Weather Factors vs. AQI Correlation
Correlation heatmap examining the relationship between `Temperature_C`, `Humidity_%`, `Wind_Speed_kmh`, and `AQI`.
![Weather vs AQI Correlation](5_weather_vs_aqi_correlation.png)

---

## 💡 Key Business & Environmental Insights
*(Apne charts dekh kar brackets `[ ]` mein exact city/state names aur numbers fill kar dein)*
1. **Regional Disparity:** **[Top Polluted City]** recorded the highest average AQI, while **[Cleanest City]** maintained the cleanest air quality.
2. **State-Level Focus:** **[Top State]** requires the highest policy and emission-control priority based on average AQI.
3. **Primary Pollutants:** **[Top Pollutant, e.g., PM2.5 / PM10]** drives the highest average AQI spikes compared to other tracked gases.
4. **Weather Impact:** Correlation analysis shows that meteorological factors (`Temperature`, `Humidity`, `Wind Speed`) alone have a weak direct linear correlation with AQI in this snapshot, indicating that **emission sources** (traffic, industry, seasonal burning) remain the dominant driver.

---

## 📂 Repository Structure
```text
India-air-quality-analysis/
├── Untitled0.ipynb                      # Complete Python EDA notebook
├── 1_cleanest_vs_polluted_cities.png    # City-wise AQI comparison
├── 2_aqi_bucket_distribution.png        # AQI category distribution
├── 3_top_polluted_states.png            # State-wise pollution ranking
├── 4_pollutant_wise_aqi.png             # Pollutant-wise AQI impact
├── 5_weather_vs_aqi_correlation.png     # Weather vs AQI correlation heatmap
└── README.md                            # Project documentation
