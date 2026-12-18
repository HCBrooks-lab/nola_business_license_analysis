# New Orleans Business License Analysis

## Business Problem

City planners, economic analysts, and local stakeholders need to understand how business activity changes across time and geography to support economic development decisions.

This project analyzes active business license data from New Orleans to identify long-term growth trends, seasonal patterns, industry concentration, and geographic clustering.

## Key Findings

- Business license starts show sustained long-term growth with noticeable year-to-year variation.
- Q4 consistently demonstrates elevated business creation activity.
- Business activity is heavily concentrated within specific commercial zones and ZIP codes.
- Vendor and event-related business categories experienced notable growth in recent years.
- New Orleans accounts for 10,028 of the 10,896 source records.
- ZIP code 70130 has the highest license record count (1,724).
- ZIP code 70119 has the greatest business type diversity (235).
- Full Service Restaurants were among the most frequently recorded business types.
- Missing business names affect 2,720 records (27.12%). 

## Interactive Project

[View Full Interactive Project (GitHub Pages)](https://hcbrooks-lab.github.io/nola_business_license_analysis/)

## Project Snapshot

This project analyzes approximately 10,900 active business license records using Python, Pandas, data visualization, and geospatial mapping. The dataset includes records through 2026, while time-based comparisons use complete years from 2000 through 2025.

## Project Overview

This project examines active business license records from New Orleans to understand how business activity changes across time, industry categories, and geographic areas.

Using time-series analysis, category aggregation, and geospatial visualization, the project explores when business formation increased, which business types were most common, and where licensed businesses were concentrated from 2000 through 2025.

Also, this project includes SQL analysis using SQLite, in addition to the existing Python analysis and Tableau visuals. 


## SQL Analysis

SQL was used with SQLite to further examine New Orleans business license records and identify patterns in business types, names, geographic distributionm and business start dates. 

The analysis has 10 SQL queries covering: 

**Dataset Overview:** Examoines record counts and business start date ranges. 
**Geographic Distribution:** Reviews license records by city and ZIP code. 
**Business Type Distribution:** Identifies the most frequently recorded business categories in New Orleans. 
**Business Name Distribution:** Identifies the business names that appear most frequently in the license records. 
**Annual Trends:** Examines business start year patterns from 2000-2025 and tracks trends among the five most common business types. 
**Geographic Business Diversity:** Compares the number of distinct business types represented across New Orleans ZIP codes. 
**Data Quality:** Evaluates missing values, blank fields, and placeholder business start dates. 

The SQL analysis was performed in Jupyter Notebook using SQLite. Query results were reviewed to identify patterns, support findings, and evaluate potential data quality limitations. 

**SQL Analysis Notebook:** [View SQL Analysis](https://github.com/HCBrooks-lab/nola_business_license_analysis/blob/main/notebooks/nola_sql_analysis.ipynb)


## How I Approached the Analysis

- **Question:** I wanted to understand how licensed business activity changed across New Orleans from 2000 through 2025, including when activity increased, which business types were most common, and where businesses were concentrated.
- **Approach:** I cleaned and standardized the license records, then grouped them by starting year, quarter, business type, and location. I used trend charts, category comparisons, and maps so that each question could be examined in a format suited to the data.
- **Reasoning:** Yearly and quarterly totals reveal timing patterns that individual records cannot show. Grouping by business type shows whether activity is spread across many industries or concentrated in a smaller number, while mapping the records makes geographic clusters easier to identify.
- **Validation:** I reviewed record totals before and after cleaning, checked date and location fields for missing or incorrectly formatted values, and compared grouped totals with the underlying records. The incomplete 2026 period was excluded from time-based comparisons so that a partial year would not be compared with complete years.
- **Conclusion and limitations:** The results show when and where active business license records are concentrated, but they do not explain why the patterns occurred. Tourism, economic conditions, policy changes, and other outside factors would require additional data before drawing cause-and-effect conclusions.

## Recommendations

- Monitor commercial areas experiencing growth to help anticipate future zoning, infrastructure, and development needs.
- Review whether permitting resources should be adjusted during periods that have historically shown higher Q4 activity.
- Examine the recent growth of vendor and event-related categories to determine whether targeted business support or industry-specific planning may be useful.

## Skills Demonstrated

- Exploratory Data Analysis (EDA)
- Data Cleaning and Transformation (Python/Pandas)
- Time-Series Trend Analysis
- SQL Querying
- Business Category and Industry Analysis
- Geospatial Analysis and Mapping (Folium)
- Data Visualization and Storytelling
- Insight Development and Business Recommendations

## Methodology
The analysis followed a structured data preparation and exploration process:

- Collected active business license records from the City of New Orleans open data portal.
- Cleaned and standardized business, date, category, and location fields.
- Removed incomplete records and corrected formatting inconsistencies.
- Reviewed record counts and key fields to confirm that cleaning steps produced reasonable results.
- Excluded incomplete 2026 data from time-based comparisons.
- Performed time-series analysis to evaluate long-term and quarterly business opening trends.
- Aggregated business categories to identify the most common and fastest-growing types.
- Created geospatial visuals to examine business concentration across New Orleans.
- Developed static and interactive visuals to communicate the findings clearly.

## Tools & Technologies

- Python
- Pandas
- Matplotlib
- Seaborn
- Folium (Geospatial Analysis)
- SQL
- VS Code



## Visualizations
### Business Starts Over Time (2000–2025)

Business license starts demonstrate long-term growth across New Orleans despite periodic year-to-year fluctuations. The incomplete 2026 period was excluded so that every year in the comparison represents a complete reporting period.

![Business Starts Over Time](docs/images/business_type_trends_over_time.png)

---

### Top 10 Business Types in New Orleans

Business activity is concentrated within a relatively small number of categories. Comparing category totals helps identify which types of businesses have the strongest presence in the active license data.

![Top 10 Business Types](docs/images/top_10_business_types.png)

---

### Geographic Distribution of Businesses

Licensed businesses are concentrated within key commercial corridors and ZIP code areas throughout New Orleans. Mapping the records makes these geographic clusters easier to recognize than reviewing individual addresses or ZIP codes in a table.

![Business Density Map](docs/images/business_density_heatmap.png)

*View the interactive map on GitHub Pages:*  
[Open Interactive Business Density Map](https://hcbrooks-lab.github.io/nola_business_license_analysis/business_density_map.html)

## Dataset

- **Source:** City of New Orleans Active Occupational Licenses
- **Records:** Approximately 10,900 business license records
- **Dataset time range:** 2000–2026
- **Analysis time range:** 2000–2025
- **Granularity:** Individual business license records

## Data Quality and Limitations

Data quality checks were performed using SQL to identify missing values, blank fields, and potential inconsistencies within the New Orleans business license records.

The analysis identified the following limitations:

- **Missing Business Names:** 2,720 records (27.12%) had missing or blank business names. This limits the completeness of business-name analysis and may affect the interpretation of frequently appearing business names.
- **Missing Business Types:** Only 2 records (0.02%) had missing or blank business types.
- **ZIP Code Completeness:** No missing or blank ZIP codes were identified. ZIP codes were normalized to 5 digit values to combine records with ZIP+4 formatting.
- **Business Start Dates:** No missing, blank, or unparseable business start dates were identified. However, 10 records (0.10%) contained the placeholder date `1900-01-02`, which may not represent the actual business start dates.
- **License Records vs. Unique Businesses:** The dataset contains business license records, which should not be interpreted as a count of unique operating businesses. A business may have multiple license records.

These limitations were considered while completing the analysis. In particular, missing business names and placeholder dates may affect certain findings, while differences in license record volume should not automatically be interpreted as differences in the number of unique businesses.

## Future Improvements

- Incorporate demographic and economic indicators to explore factors associated with business growth.
- Compare business formation trends with tourism, employment, and broader economic data.
- Expand the geographic analysis to evaluate activity by neighborhood and ZIP code.
- Conduct deeper industry-specific analysis to identify emerging business sectors.

## Author

H. Brooks
