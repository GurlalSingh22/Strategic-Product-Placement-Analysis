Strategic Product Placement Analysis: Unveiling Sales Impact
This project focuses on analyzing how product positioning within retail environments influences sales volume and pricing strategies. By leveraging Tableau for data visualization and Flask for web integration, this project provides an interactive dashboard to help businesses optimize their store layouts.


👥 Team Members
Gourav Kumar – Team Lead

Gurlal Singh – Member

Hans Raj – Member

Hans Kumar – Member


🚀 Project Overview
The primary goal of this analysis is to identify "hotspots" in retail stores (like End-caps or Front of Store) and understand which product categories (Clothing, Electronics, Food) perform best at specific locations.

Key Insights:
High Traffic Drivers: Product placement at the Front of Store and End-caps significantly increases sales volume compared to traditional aisles.

Category Performance: The Clothing category shows the highest average sales volume across various demographics.

Seasonal Impact: Sales trends fluctuate based on seasonal promotions and competitor pricing.

🛠️ Tech Stack
Data Visualization: Tableau Public

Web Framework: Flask (Python)

Frontend: Bootstrap 5, HTML5, CSS3

Version Control: GitHub


⚙️ Detailed Working & Workflow
1. Data Collection & Preparation
We utilized a retail dataset containing variables like Product ID, Category, Price, Position, and Sales Volume. The data was cleaned in Tableau to ensure correct data types (e.g., converting Price to decimal numbers) and filtering out null values.

2. Data Visualization & Storytelling
Multiple sheets were created in Tableau to analyze:

Average Sales Volume vs. Product Category

Foot Traffic vs. Product Position

Competitor Price Comparison
A Tableau Story was built with 3 specific scenes to walk stakeholders through the data insights sequentially.

3. Web Integration (Flask & Bootstrap)
To make the analysis accessible to non-technical users, we integrated the Tableau Dashboard into a web application:

The Dashboard was published to Tableau Public.

The Embed Code was extracted and integrated into a responsive Bootstrap template.

A Flask server (app.py) was used to route and render the interactive dashboard live