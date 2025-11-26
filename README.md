# AMAZON-SALES-DASHBOARD
This interactive Amazon Sales Dashboard unifies insights across physical products and Prime Video content. Its primary objective is to enable stakeholders to move past static reports, supporting data-driven decisions on inventory, marketing, content acquisition, and seasonal planning.
This dashboard was created to provide a unified, interactive view of Amazon's sales performance, offering strategic insights across both physical product sales and digital content performance (Prime Video). The primary objective is to enable stakeholders to move beyond static reporting and make data-driven decisions related to inventory, marketing spend, content acquisition, and seasonal planning.

🛠️ **Data Pipeline & Tools**
The solution was developed through a complete end-to-end data analysis process:

Data Sourcing & Cleaning (Excel): Initial raw sales data, transactional logs, and Prime content catalogs were aggregated and cleaned using Microsoft Excel. This ensured data quality and consistency before loading.

Data Modeling & Transformation (SQL): SQL was used to build the foundational data model. This involved performing complex ETL (Extract, Transform, Load) operations, creating star schema relationships, calculating key metrics (like Year-to-Date totals and percentages), and defining the logic for cross-filtering.

Visualization & Interactivity (Power BI): The final dashboard was built in Microsoft Power BI, utilizing measures and calculated columns to provide real-time, drill-down capabilities. The design is structured with a clean visual hierarchy, divided into two distinct reports: Amazon Products and Amazon Prime.

**📊 Key Performance Indicators (KPIs) & Metrics**
The dashboard tracks and visualizes the following critical metrics:

Financial Health: Total Sales, YTD Sales, QTD Sales.

Volume Metrics: Total Products Sold, Total No of Movies, Total No of Reviews.

Time-Based Analysis: Sales performance by Month, Week, and Year to identify seasonal peaks and growth trends.

**🔎 Core Insights & Business Value**
The interactive charts and tables reveal several high-value business insights:

**Amazon Product Sales**
Category Dominance: Identified that Men Shoes is the most significant sales driver, accounting for over 43% of YTD Sales, enabling a focused inventory and marketing strategy.

Seasonal Peaks: Confirmed clear sales spikes in October and December, crucial for timely promotional planning and inventory management in Q4.

Sales Distribution: Visualized the sales breakdown by Product Category and Sub-Category to identify underperforming or emerging segments.

**Amazon Prime Content**
Content Strategy: Showed the aggressive growth in Total Movie Counts by Release Year, with a major surge in 2022, validating a strong content acquisition strategy.

Top Performer Analysis: Highlighted the revenue and engagement power of top titles (e.g., "God's Cou...") to inform future content investment criteria.

Quality Segmentation: Provided a breakdown of sales by Video Quality (Prime Video, Blu-ray, etc.), helping to price and market different content tiers effectively.

**⚙️ Interactivity Features**
The dashboard is fully interactive, allowing users to:

Filter the entire report by Time Period (Year/Month).

Cross-filter visuals by selecting any category or movie title.

Drill down on time series charts for a more granular view of weekly performance.
