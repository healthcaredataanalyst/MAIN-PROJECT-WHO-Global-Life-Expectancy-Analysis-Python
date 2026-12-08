# Global Life Expectancy Trends and Healthcare Analysis Using Python

## 1. Project Overview

This project focuses on analyzing global life expectancy trends using real-world healthcare data obtained from the World Health Organization (WHO) Global Health Observatory (GHO).

The project applies Python-based data analytics techniques to explore life expectancy patterns across countries, regions, years and demographic groups. It aims to identify geographical disparities, historical trends, gender differences and potential public health challenges through statistical analysis and data visualization.

## 2. Problem Statement

Life expectancy is an important indicator of population health, healthcare accessibility and socioeconomic development.

Despite improvements in healthcare systems, significant differences in life expectancy may exist across countries, regions and demographic groups.

This project aims to analyze WHO life expectancy data to identify meaningful patterns, investigate health disparities and provide insights that can support further healthcare research and evidence-based decision-making.

## 3. Project Objectives

- Analyze global life expectancy trends over time.
- Identify countries with the highest and lowest life expectancy.
- Compare male and female life expectancy.
- Examine regional differences in population health.
- Identify distributions, correlations and unusual observations.
- Develop meaningful healthcare visualizations.
- Generate actionable insights and potential healthcare recommendations.

## 4. Dataset Description

**Data Source:** World Health Organization (WHO)

**Database:** Global Health Observatory (GHO)

**Indicator:** Life Expectancy at Birth

**Indicator Code:** WHOSIS_000001

**Dataset URL:** https://ghoapi.azureedge.net/api/WHOSIS_000001

**Official Website:** https://www.who.int/data/gho

**Dataset Format:** JSON (original), Excel and CSV (processed)

### Data Dictionary

| Attribute | Description |
|---|---|
| IndicatorCode | Unique WHO health indicator code |
| SpatialDimType | Geographical classification type |
| SpatialDim | Country or geographical location code |
| TimeDimType | Time dimension classification |
| TimeDim | Year of observation |
| Dim1Type | Demographic dimension type |
| Dim1 | Sex classification |
| ParentLocation | WHO geographical region |
| ParentLocationCode | WHO region code |
| NumericValue | Estimated life expectancy in years |
| Value | Formatted life expectancy estimate |
| Low | Lower uncertainty interval bound |
| High | Upper uncertainty interval bound |
| Date | Record update timestamp, where available |

### Derived Columns

| Attribute | Description |
|---|---|
| Life_Expectancy_Category | Low, Moderate or High life expectancy |
| Decade | Year grouped into decades |
| Interval_Width | Difference between upper and lower uncertainty bounds |
| Gender | Readable male or female classification |

The life expectancy categories were created for analytical purposes and are not official WHO classifications.

## 5. Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Programming and data analysis |
| Pandas | Data cleaning, manipulation and aggregation |
| NumPy | Numerical calculations |
| Matplotlib | Statistical visualization |
| Seaborn | Exploratory data visualization |
| Plotly | Interactive geographical visualization |
| Google Colab | Python development environment |
| Microsoft Excel | Cleaned dataset storage and verification |
| GitHub | Project documentation and version control |

## 6. Project Methodology

### Step 1: Data Loading and Initial Overview

- Imported the WHO dataset using Pandas.
- Examined the number of rows and columns.
- Identified numerical and categorical data types.
- Reviewed initial observations using head(), info() and describe().

### Step 2: Data Pre-processing

- Identified and handled missing values.
- Removed completely empty columns.
- Removed exact duplicate records.
- Corrected inappropriate data types.
- Created derived columns for additional analysis.
- Filtered and aggregated relevant healthcare observations.
- Exported the cleaned dataset into Excel format.

### Step 3: Exploratory Data Analysis (EDA)

- Calculated descriptive statistics.
- Examined life expectancy distributions.
- Analyzed annual life expectancy trends.
- Compared countries and WHO regions.
- Evaluated male and female life expectancy.
- Identified potential outliers.
- Performed correlation analysis.

### Step 4: Data Visualization

Created visualizations using Matplotlib, Seaborn and Plotly to communicate healthcare patterns and statistical relationships.

### Step 5: Insight Generation

Interpreted analytical results to identify geographical disparities, demographic differences, historical patterns and potential areas for further public health investigation.

## 7. Data Visualizations

| Visualization | Analytical Purpose |
|---|---|
| Bar Chart | Identify countries with the highest and lowest life expectancy |
| Line Chart | Analyze annual life expectancy trends |
| Pie Chart | Examine life expectancy category distribution |
| Histogram | Understand life expectancy frequency distribution |
| Box Plot | Compare male and female distributions and identify outliers |
| Scatter Plot | Examine relationships between male and female life expectancy |
| Heatmap | Analyze numerical correlations |
| Choropleth Map | Visualize geographical life expectancy differences |
| Subplots | Present multiple analytical perspectives in a combined dashboard |

### Healthcare Analytics Dashboard

![WHO Life Expectancy Dashboard](images/WHO_Life_Expectancy_Dashboard.png)

## 8. Key Findings and Insights

### Descriptive Analytics – What happened?

- Examined average, minimum, maximum and median life expectancy.
- Identified countries with higher and lower life expectancy estimates.
- Compared life expectancy across regions and demographic groups.

### Diagnostic Analytics – Why might it have happened?

- Investigated geographical and gender-based disparities.
- Examined unusual life expectancy observations using the IQR method.
- Identified statistical relationships through correlation analysis.

Additional healthcare and socioeconomic indicators are required to establish the underlying causes of these disparities.

### Predictive Analytics – What might happen?

Historical life expectancy trends provide a foundation for future forecasting. Regression and time-series models could be developed and validated to estimate future life expectancy.

Predictive modeling is proposed as future work.

### Prescriptive Analytics – What should be done?

- Investigate healthcare accessibility in lower-life-expectancy regions.
- Evaluate preventive healthcare opportunities.
- Monitor geographical and demographic health disparities.
- Integrate additional public health indicators to support healthcare planning.

### Key Performance Indicators

| KPI | Result |
|---|---|
| Latest available year | 2003 |
| Total countries analyzed | 185 |
| Average country life expectancy | 72.60 years |
| Highest life expectancy country | JAPAN(JPN) |
| Lowest life expectancy country | Central African Republic |
| Maximum life expectancy gap | 31.2 years |
| Average male life expectancy | 70.98 |
| Average female life expectancy | 75.38 |
| Average gender gap | 4.41 |

## 9. Recommendations

- Investigate barriers to healthcare accessibility in countries with lower life expectancy.
- Strengthen preventive healthcare and public health monitoring.
- Investigate factors contributing to gender-based health disparities.
- Evaluate regional healthcare inequalities to support resource allocation.
- Integrate healthcare expenditure, mortality, disease prevalence and socioeconomic datasets.
- Develop validated predictive models for future life expectancy forecasting.
- Develop interactive healthcare dashboards for ongoing monitoring.

## 10. Project Limitations

- The dataset contains population-level estimates rather than individual patient records.
- Life expectancy data alone cannot establish the causes of healthcare disparities.
- Missing observations and changes in country coverage may affect historical comparisons.
- Country averages are unweighted unless population weights are explicitly applied.
- Correlation does not imply causation.
- Predictive modeling requires additional development and validation.

## 11. Skills Demonstrated

- Python Programming
- Healthcare Data Analytics
- Data Cleaning and Pre-processing
- Exploratory Data Analysis
- Statistical Analysis
- Data Transformation
- Data Aggregation
- Data Visualization
- Healthcare KPI Analysis
- Analytical Thinking
- Problem Solving
- Insight Generation
- Technical Documentation

## 12. How to Run the Project

1. Download or clone the GitHub repository.
2. Open the Jupyter Notebook file using Google Colab.
3. Install or import the required Python libraries.
4. Load the WHO healthcare dataset.
5. Execute the notebook cells sequentially.
6. Review the statistical results and visualizations.

Required Python libraries:

- pandas
- numpy
- matplotlib
- seaborn
- plotly
- openpyxl

## 13. Conclusion

The Global Life Expectancy Trends and Healthcare Analysis project demonstrates the practical application of Python-based data analytics techniques to real-world healthcare data.

Through data preprocessing, exploratory data analysis, statistical analysis and visualization, this project provides a structured approach to understanding life expectancy trends, geographical differences and demographic health disparities.

The project establishes a foundation for further healthcare research, predictive analytics and evidence-based public health decision-making.

## 14. Author

SILAMBARASAN

Aspiring Healthcare Data Analyst | Healthcare Revenue Cycle Management Professional | Medical Coding | Python | SQL | Power BI | Excel

- LinkedIn: www.linkedin.com/in/silambarasankasilingam
- GitHub: https://github.com/healthcaredataanalyst


## 15. Acknowledgement

Special acknowledgement to the World Health Organization (WHO) for providing publicly accessible healthcare data through the Global Health Observatory, supporting healthcare research and data-driven analysis.
