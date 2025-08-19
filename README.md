# Agriculture-Dataset
## 📚 Project overview
---
This project contains 2,500 rows and 15 columns, describing farm-level information. Key columns include:
- Farm_ID (unique integer)
- Region (categorical: noisy variants of “North, South, East, West”)
- Crop_Type (categorical: noisy variants of “Wheat, Corn, Rice, Soybean, Barley, Cotton”)
- Planting_Date (datetime)
- Harvest_Date (datetime)
- Area_ha (float)
- Yield_kg (integer)
- Irrigation_Type (categorical: noisy variants of “None, Drip, Sprinkler, Flood”)
- Soil_Type (categorical: noisy variants of “Loam, Clay, Sandy, Silt, Peat”)
- Fertilizer_Used (categorical: noisy variants of “None, Organic, Nitrogen-based, Phosphate-based, Mixed”)
- Pesticide_Used (categorical: noisy variants of “None, Herbicide, Insecticide, Fungicide, Mixed”)
- Rainfall_mm (float)
- Avg_Temperature_C (float)
- Farmer_Age (integer)
- Organic (Yes/No)

## 📊 Data Sources
- Synthetic agriculture dataset

## 🛠️ Tools
- Jupyter notebook - for data cleaning
- seaborn
- matplotlip - for data visualizaton

## 🧹 Data cleaning
- Load and inspect data
- Rename and standerdize columns
- Clean noisy categorical values
- Handling dates and derive new features
- Check for missing values
- Remove duplicates
- Export cleaned data

## 🔍 Exploratory Data Analysis
- Summary statistics
- Distribution of variables
- Relationships between variables

## 📋 Results
- Higher yields
- Lower cost
- Better resource efficiency

## 💡 Recommendations
🌍 Regional & Crop Planning
- Focus more investment and extension services in regions with low yield per hectare — they may benefit from improved irrigation or soil management.

- Encourage diversification of crops in regions where one crop dominates; this spreads risk and improves food security.

💧 Irrigation & Soil Management
- Promote drip irrigation systems since they consistently show higher yield efficiency compared to flood or no irrigation.

- Provide targeted soil improvement programs — for example, loam and clay soils showed better performance than sandy soils, so sandy-soil farms may need organic matter or soil conditioners.

🌾 Fertilizer & Pesticide Use
- Encourage balanced fertilizer use — excessive nitrogen or phosphate-based fertilizers may not significantly increase yield and could harm long-term soil health.

- Farmers using mixed organic inputs achieve competitive yields, suggesting sustainable farming practices can be both productive and environmentally friendly.

- Promote integrated pest management (IPM) since farms with mixed pesticide use often balance pest control without over-reliance on a single chemical.

☁️ Climate & Rainfall Considerations
- Monitor rainfall trends: yields improve with moderate rainfall, but extreme rainfall variability reduces yield efficiency. Irrigation support should focus on regions with low and inconsistent rainfall.

- Support climate-resilient crops in hotter regions, as higher average temperatures negatively correlate with yields in some cases.

👩‍🌾 Farmer Demographics
- Younger and middle-aged farmers (25–45 years) tend to adopt more efficient practices (irrigation, fertilizer mix). Training programs should target older farmers to boost technology adoption.

- Promote organic certification programs to farmers who are already practicing sustainable methods, opening access to premium markets.

⏳ Harvest & Productivity
- Crops with longer growing periods (e.g., rice) could benefit from yield-enhancing interventions such as better irrigation scheduling and improved pest/disease management.

- Farms with consistently high yields per hectare could be used as model demonstration farms for knowledge-sharing across regions.

## ⚠️ Limitations
Synthetic Nature of Data
- The dataset is artificially generated, so patterns may not fully reflect real-world farming conditions.

- Relationships between variables (e.g., rainfall and yield) may not be as complex as in actual data.

Noise in Categorical Variables
- Although cleaned, noisy values may still introduce bias (e.g., misclassified regions or crop types).
  
No Cost/Profit Data
- While yield is measured, there’s no economic data (input costs, market prices), limiting ability to make profitability recommendations.

Climate Simplification
- Only rainfall and average temperature are considered; real crop performance depends on more complex weather patterns (humidity, sunlight hours, extreme events).

Farmer Profile Limited
- Only age is included. Other critical demographic factors (education, experience, gender, access to credit) are missing, which could better explain differences in farm performance.

Temporal Scope
- Planting and harvest dates allow analysis of time-to-harvest, but there’s no clear indication if data spans multiple years with consistent trends. This limits seasonal/climate change insights.

Geographic Generalization
- “Regions” are broad (North, South, East, West) with no finer geographical detail (soil maps, local climate zones), which reduces location-specific recommendations.
