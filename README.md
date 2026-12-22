# Agriculture-Crop-Production-Analysis
Power BI dashboard analysinAgriculture and Crop production in India by year, season, state and crop using production, area and yield data.
power-bi, data-analysis, agriculture, crop-production, dashboard, dax
# Agriculture and Crop Production Analysis

## 1. Project Overview
This project analyses agriculture and crop production in India using Python and Power BI.
Python is used for data cleaning, and Power BI is used for dashboard and visualization.
The dashboard shows production trends by year, season, state, district and crop.

## 2. Tools Used
- Python
- Pandas
- Power BI Desktop
- DAX
- CSV Dataset

## 3. Dataset
The dataset contains crop production records with these fields:
- State
- District
- Crop Year
- Season
- Crop
- Area
- Production
- Yield

## 4. Data Cleaning in Python
- Removed missing values
- Removed duplicate records
- Checked data types for year, area, production and yield
- Cleaned state, season and crop names
- Created yield in kg per hectare
- Saved final dataset as Crop_Production_CLEAN.csv

## 5. Power BI Dashboard
Dashboard pages created:
1. Title Page
2. Overview
3. Season-wise Production by Year
4. State-wise Analysis
5. Crop-wise Analysis

## 6. Key Measures Created in DAX
- Total Production
- Total Area
- Average Yield
- Year-wise Production
- Season-wise Production

## 7. Key Insights
- Production changes every year based on season and crop type.
- Kharif and Rabi are the major crop seasons in India.
- Some states contribute the highest crop production.
- Yield helps identify which crop gives more production per unit area.
- Slicers help compare production by year, season, state and crop.

## 8. Project Files
- data_cleaning.ipynb - Python data cleaning file
- Crop_Production_CLEAN.csv - Cleaned dataset
- Agriculture_Crop_Production_Analysis.pbix - Power BI dashboard file
- Screenshots - Dashboard images

## 9. How to Use
1. Download the cleaned CSV and Power BI file.
2. Open the .pbix file in Power BI Desktop.
3. Use Year, Season, State and Crop slicers to filter the dashboard.


### Dashboard Screenshots

![Introduction](Introduction.png)

![Overview](Overview.png)

![Season-wise Production by Year](Season-wise%20Production%20by%20Year.png)

![Seasonal Analysis](Seasonal%20Analysis.png)

![State Production](State%20Production.png)

## 10. Author
Hariharan Gopal


