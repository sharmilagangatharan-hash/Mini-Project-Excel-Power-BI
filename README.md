   ## INTER- STATE RENEWABLE ENERGY GENERATION ANALYSIS
# Introduction:
<This project aims to analyze India’s Renewable Energy generation and Power Outage trends using multi-sheet data.

<It leverages Excel for data cleaning and initial insights, and Power BI for advanced data modeling, DAX calculations, and interactive dashboard development to provide actionable intelligence for the power sector.
## 📖 Table of Contents:
- [Project Overview & Objective](#-project-overview--Objective)
- [Data Source](#-data-source)
- [Problem Statement](#-Problem-Statement)
- [Attribute (column or Feature) Details](#-Attribute-(Column-or-Feature)-Details)
- [Tools & Technologies](#-tools--technologies)
- [Data Cleaning & Preparation](#-data-cleaning--preparation)
- [Data Modelling and DAX](Data-Modelling-and-DAX)
- [Analysis and Visualization](#-Analysis-and-Visualization)
- [Key Findings](#-key-Findings)
- [Analysis Insight](#-Analysis-insights)
- [Recommendations](#-recommendations)
- [How to Use](#-how-to-use)

 ## 📊 Project Overview:
  -**Overview:**
  
  -This project focuses on analysing renewable energy generation data of Inter-State Generating Stations (ISGS) using Microsoft Excel and Microsoft Power BI.
  
  -The dataset contains information related to different states, regions, renewable energy types, generating stations, installed capacity, actual power generation, energy availability, and power outage details.

  -**Objective:**
  
  -To clean and preprocess raw renewable energy data using Excel.
  
  -To analyse renewable energy generation across Indian states and regions.
  
  -To identify high-performing and low-performing renewable energy stations.
  
  -To study the contribution of solar, wind, and other renewable energy sources.
  
  -To analyse power outage patterns and energy availability.

  -To create data relationships and data models in Power BI.
  
  -To develop an interactive dashboard for visual analysis and reporting.
  ## 🗂️ Data Source: (https://indiadataportal.com/search?page=1&sortBy=lastModified&sectors=Energy)
  **Source Description and Timeline:**
  India Data Portal / Central Electricity Authority (CEA) / Power System Operational Data/ Government Renewable Energy and Power Generation Dataset/ Renewable Energy Generation Records from 2017 – 2025.
  
  **Domain:** 
  Renewable Energy/ Solar & Wind Energy/ Private & Central/ Power Generation and Energy Management.
  ## ⚠️ Problem Statement:
  -To analyse renewable energy generation performance across different states and regions to identify high-performing and low-performing areas.
  
  -To study the contribution of solar, wind, and other renewable energy source in total power generation.
	
  -To study regional differences in renewable energy production and availability across India. 
  
  -To monitor renewable energy utilization and understand variations in generation output.
  
  -To support decision-making in renewable energy management through analytical insights. 
  
  -To improve understanding of renewable energy performance and operational challenges in Inter-State Generating Stations (ISGS).
  ## 📑 Attribute (Column / Features) Details:
  
| Attribute Name | Data Type | Description |
|----------------|-----------|-------------|
| Date | Date | Date of the record (Daily data) |
| State-Name | Text | Name of the Indian State |
| State-Code | Text / Integer | Unique code for each state |
| Region | Categorical | Geographical region (Northern, Southern, Western, Eastern, North-Eastern) |
| Renewable Energy Park | Text | Name of the Renewable Energy Park |
| Station | Text | Name of the Power Station / Plant |
| Sector | Categorical | Sector of ownership (Central, State, Private) |
| Owner | Text | Owner / Company name |
| Station-Type | Categorical | Type of Plant (Thermal, Hydro, Nuclear, Solar, Wind) |
| Installed-Capacity | Decimal Number (MW) | Total Installed Capacity of the plant in Mega Watts |
| Actual-Generation | Decimal Number (MU) | Actual Energy Generated in Million Units |
| Total Renewable Energy | Decimal Number (MU) | Total renewable energy generated |
| Wind Energy | Decimal Number (MU) | Energy generated from Wind |
| Solar Energy | Decimal Number (MU) | Energy generated from Solar |
| Other Renewable Energy | Decimal Number (MU) | Energy generated from other renewable sources |
| Energy-Requirement | Decimal Number (MU) | Total Energy demanded by the state |
| Energy-Availability | Decimal Number (MU) | Total Energy actually available |
| Outage | Decimal Number (MU) | Energy shortage / Outage in Million Units |
| Monitored Capacity | Decimal Number (MW) | Total monitored capacity of the plant |
| Cap-Under-Outage | Decimal Number (MW) | Capacity that is under outage |
| New Outage Type | Categorical | Type of Outage (Long Duration Outage, Short Duration Outage, Planned, etc.) |
## 🛠️ Tools & Technologies:
- **Data Cleaning & Exploration**: Microsoft Excel (Pivot Tables, Data Transformation).
- **Data Modeling**: Power BI Desktop (Star Schema).
- **Advanced Analytics**: DAX (Data Analysis Expressions).
- **Data Transformation**: Power Query Editor.
- **Dashboard & Visualization**: Power BI (Cards, Charts, Map, Matrix, Treemap, Funnel, Slicers & Bookmarks).
- **Reporting**: Microsoft Word & PowerPoint.
## 🧹 Data Pre-Processing (Excel / Power Query)

- **Data Cleaning & Transformation**: 
  - Removed duplicate records.
  - Handled missing values.
  - Corrected data types.
  - Standardized date formats.
  - Created new calculated columns (Year, Month).

- **Filtering & Sorting**: 
  - Applied necessary filters to focus on relevant data.
  - Sorted data by Date, State, and Capacity for better analysis.

- **Exploratory Analysis**: 
  - Built multiple Pivot Tables in Excel to gain initial insights from all four sheets.
  - Performed state-wise, month-wise, and type-wise summarization.

 ## 🧩Data Modelling and ⚡ DAX (Power BI):
- **Data Modelling**: Established a professional data model by creating relationships between tables with proper Many-to-Many cardinality. Created essential Dimension tables such as **Date Table**, **State Dimension**, and **Plant Dimension** for efficient analysis and time intelligence.

- **Calculated Columns & DAX Measures**: Implemented advanced DAX formulas to derive key performance metrics from the four sheets.

  ### DAX Measures:
- **Total Generation (MU)** = `SUM('Renewable_Generation'[Actual_Generation])`
- **Total Outage (MU)** = `SUM('Demand_Outage'[Outage])`
- **Plant Load Factor (PLF %)** = Advanced measure calculating efficiency using Installed Capacity and Actual Generation
- **Energy Availability %** = Percentage of energy supplied vs demanded
- **Renewable Share %** = Contribution of renewable energy in total generation
- **Outage %** = Impact of outages on total capacity
- **YoY Growth %** = Year-over-Year performance comparison

  ### Calculated Columns:
- **Year**, **Month Name**, **YearMonth**
- **Performance Category** (Excellent / Good / Average / Poor)
- **Outage Severity** (High / Medium / Low)
- **Energy Shortage (MU)**
## 📈 Analysis and Visualizations (Power BI)

  ### Dashboard Features

- Developed a comprehensive **interactive dashboard** in Power BI to provide deep insights into renewable energy generation and power outage patterns.
- The dashboard includes multiple visualizations to effectively communicate key findings from the four-sheet dataset.

  ### Visualizations Used:

- **Clustered Column Charts** – For comparing Generation vs Outage by State and Region.
- **Line / Area Charts** – To show trends and patterns over time (Monthly & Yearly).
- **Donut Charts** – To display Renewable Energy Mix (Solar, Wind, Others).
- **KPI Cards** – For key metrics such as Total Generation, PLF%, Renewable Share%, and Energy Availability%.
- **Treemap** – To visualize Outage distribution by Power Stations and Plants.
- **Matrix** – For detailed state-wise and station-wise analysis with drill-down capability.
- **Map** – India Map showing state-wise performance using color intensity.
- **Tables** – For raw data summary and ranking of top/bottom performers.

  ### Interactive Features:
- Slicers for Year, State, Region, and Energy Type.
- Drill-down functionality in Matrix and Charts.
- Bookmarks for quick navigation between different views.
- Cross-filtering across all visuals.
  
## Drill Down:
  <img width="870" height="436" alt="image" src="https://github.com/user-attachments/assets/71dc7115-9866-48ce-a7ae-4a93caa2dc58" />
  <img width="880" height="430" alt="image" src="https://github.com/user-attachments/assets/237aa8fe-9519-467e-b7e3-a31deee4fd16" />

## Bookmarks:
<img width="940" height="721" alt="image" src="https://github.com/user-attachments/assets/a0230edc-bfcb-49e6-90bf-8220ab036304" />

## Filter:
<img width="975" height="622" alt="image" src="https://github.com/user-attachments/assets/0f36e123-72db-4222-90d0-cfa3184cfb89" />

## Report:
  <img width="928" height="517" alt="image" src="https://github.com/user-attachments/assets/a6ef079a-a856-4dcb-999c-2e23fb293012" />
  
## 🎯 Key Findings

- Tamil Nadu, Rajasthan, and Gujarat are the leading states in renewable energy generation, particularly in **Wind and Solar**.
- Plant Load Factor (PLF) across most renewable stations ranges between **45% – 75%**, indicating significant scope for improvement in operational efficiency.
- Power outages remain a critical challenge, with **long-duration outages** heavily impacting thermal plants, leading to energy shortages in several states.
- Renewable energy share is gradually increasing, but it still constitutes only **25–35%** of total energy mix in most states.
- There is a clear **negative correlation** between high outage periods and renewable generation performance.

## 📊 Analysis Insights

  ### Descriptive Analysis
- The dataset shows that **Rajasthan and Tamil Nadu** contribute the highest installed capacity and actual generation in renewable energy.
- Average daily energy requirement is significantly higher than availability in many states, resulting in consistent outages.
- Solar generation peaks during summer months, while wind generation is stronger during monsoon periods.
- Central sector plants demonstrate better reliability compared to state-owned plants.

  ### Diagnostic Analysis
- Low PLF (%) in many renewable parks is mainly due to inconsistent weather patterns, maintenance issues, and grid connectivity problems.
- High outages in thermal plants are primarily caused by equipment failure, fuel shortage (coal), and planned maintenance.
- Energy shortfall is more severe in Southern and Western regions due to high demand and limited renewable integration.
- States with higher renewable penetration show relatively lower outage percentages, indicating renewables help stabilize supply.

  ### Predictive Analysis
- If current growth trends continue, renewable energy share is expected to reach **40–45%** by 2028.
- Without major improvements in plant maintenance, long-duration outages may increase during peak summer demand periods.
- States like Tamil Nadu and Gujarat are likely to maintain leadership in renewable generation, while Northern states may lag unless new projects are commissioned.
- Improving PLF by even 10% could generate additional thousands of MU annually.
## 🚀 Recommendations:
   **Prescriptive Analysis:** 

- Prioritize maintenance and modernization of thermal plants to reduce long-duration outages.
- Invest in battery storage systems and better grid infrastructure to improve renewable energy utilization.
- Implement predictive maintenance using data analytics to reduce unexpected plant outages.
- Encourage private sector participation in renewable projects in underperforming states.
- Develop state-specific strategies: Focus on **Solar** in Rajasthan/Gujarat and **Wind** in Tamil Nadu/Karnataka.
- Strengthen grid infrastructure and establish real-time monitoring systems.
## ✅ Conclusions:

- The integration of Microsoft Excel and Power BI proved highly effective for complete data analysis — from raw data processing to interactive visualization.
- Excel played a key role in data cleaning, transformation, and initial exploratory analysis using Pivot Tables.
- Power BI enabled advanced data modelling, complex DAX calculations, and the development of a dynamic, professional dashboard.
- The study highlighted strong renewable energy potential in Tamil Nadu, Rajasthan, and Gujarat, while identifying significant challenges related to plant outages and operational efficiency.
- Overall, this project successfully converted raw multi-sheet data into valuable, actionable insights to support strategic decision-making in India’s renewable energy sector.

