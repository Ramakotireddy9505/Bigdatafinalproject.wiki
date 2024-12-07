
# COVID-19 Data Analysis and Visualization

## Team Raising Thunders

**Team Members:**
- Greeshma Guduru – s564873
- Siva Priya Katta – s564220
- Rama Koti Reddy Ragipindi – s566606 (Lead)
- Varun Kumar Reddy Bhavanam – s567711
- Akhila Mylavarapu – s566600

---

## 1. Project Description

### Detailed Implementation Steps:

**Data Collection:**
- The dataset used for this project is from Kaggle: [USA Statewise Latest COVID-19 Data](https://www.kaggle.com/datasets/anandhuh/usa-statewise-latest-covid19-data).
- Download the dataset and load it into the development environment using the Python `pandas` library.

**Implementation Steps:**
1. **Data Loading and Preparation:**
   - Import necessary libraries (e.g., Pandas, Matplotlib, Seaborn).
   - Load the dataset into a Pandas DataFrame and inspect its structure.
2. **Metric Calculation:**
   - Compute key metrics like Case Fatality Rate (CFR), Recovery Rate, and Active Case Percentage for each state.
3. **Data Visualization:**
   - Create bar charts for cases, deaths, and recoveries.
   - Use scatter plots to explore relationships, such as tests vs. cases.
4. **Impact Analysis:**
   - Identify states with the highest and lowest COVID-19 impact.
   - Analyze testing rates in relation to case numbers.
5. **Correlation Analysis and Insights:**
   - Calculate correlations between variables like total cases and population.
   - Summarize key insights using a correlation heatmap.

---

## 2. Goals

### 2.1 Calculate Key Metrics for Each State:
- **Case Fatality Rate (CFR):** `Total deaths / Total cases * 100`
- **Recovery Rate:** `Total recovered / Total cases * 100`
- **Active Case Percentage:** `Active cases / Total cases * 100`

![image](https://github.com/user-attachments/assets/beada7c3-051e-41c8-9a7b-cca68e11b5ba)
![image](https://github.com/user-attachments/assets/5826c963-d3ad-4979-a270-4fbf671f3f20)


### 2.2 Visualize the Spread of COVID-19 Across States:
- **Bar Charts:** Show total cases, deaths, and recoveries per state.
- **Scatter Plot:** Visualize the relationship between total tests and total cases.

![image](https://github.com/user-attachments/assets/d3533866-3c6b-4a5f-8dfe-f5ecf6f07c6a)
![image](https://github.com/user-attachments/assets/02223447-2d66-460a-b2b8-42efb0805243)


### 2.3 Identify States with High and Low Rates of Impact:
- **Highest/Lowest Impact:** Identify states with the highest and lowest total cases and deaths.
- **Testing Analysis:** Analyze testing efficiency and rates:
  - Compare tests conducted per case.
  - Highlight states with high testing efficiency for better detection capabilities.

![image](https://github.com/user-attachments/assets/5adfc812-0ff5-4a77-85ef-8cee53733cf0)


### 2.4 Track Active Cases Across States:
- **Visualizations:**
  1. Bar Plot: Display active COVID-19 cases across states.
  2. Heatmap: Correlation between active cases, total cases, and total deaths.
- **Rank States:** Sort states by active cases and compare with total cases and deaths.
![image](https://github.com/user-attachments/assets/769fae9b-b291-4fce-80eb-8bc771b2c0ef)
![image](https://github.com/user-attachments/assets/41ccf29d-49e1-4786-b541-cb71b725a917)
![image](https://github.com/user-attachments/assets/e9eee5fb-22bb-4b7a-91ad-996ab2bc28f5)
![image](https://github.com/user-attachments/assets/098bb95c-50ff-42f5-bfd2-865d05a5c53f)



### 2.5 Correlation Analysis:
- Analyze relationships between:
  - Total cases and population size.
  - Testing rates and case numbers.
  - Total deaths and recovery rates.
- **Correlation Heatmap:**
  - Visualize the correlation matrix for variables like Total Cases, Population, Tests per Million, Cases per Million, Total Deaths, Recovery Rate, and Death Rate.

![image](https://github.com/user-attachments/assets/df7f6584-6caf-4bb9-91b3-3453c8cfb8a8)
![image](https://github.com/user-attachments/assets/951d1d52-d5a4-4940-badd-53f80dd14caa)


---

## 3. Conclusion

Through this analysis of COVID-19 data across U.S. states, we derived meaningful insights and visualized key metrics. By calculating indicators such as the Case Fatality Rate (CFR), Recovery Rate, and Active Case Percentage, we assessed the pandemic's impact at the state level. Visualizations, including bar charts and scatter plots, illustrated the spread of COVID-19 and its relationship with testing rates and total cases.

We identified states with the highest and lowest impact by analyzing total cases, deaths, and testing rates. Active case analysis highlighted ongoing challenges in pandemic management. Correlation analysis revealed relationships between variables such as total cases, population size, testing rates, and recovery rates, providing deeper insights into the crisis.

These analyses and visualizations offer valuable information for policymakers, health authorities, and the public to make informed decisions in managing the ongoing pandemic and preparing for future outbreaks.

---

## 4. Citations
- **Dataset:** USA Statewise Latest COVID-19 Data.
- **Python Libraries:** pandas, numpy, matplotlib, seaborn, plotly.
- **Tools:** Jupyter Notebook, GitHub.
- **Documentation:** Apache Kafka Docs.
