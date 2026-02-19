Financial Markets Overview Dashboard
Project Overview
This Power BI dashboard provides a high-level strategic overview of financial sectors, focusing on Market Capitalization, Profitability (EBITDA), and Valuation Metrics (P/E, P/Sales, P/Book). It is designed to help analysts quickly identify market leaders and sector-specific valuation trends.
Key Business Questions Addressed
•	Which sectors dominate the market by total valuation?
•	How does profitability (EBITDA) vary across different industries?
•	Are certain sectors potentially overvalued or undervalued relative to their sales and book value?
•	What is the count of reporting entities within each sector?
Key Features & Visualizations
1. Executive Summary (KPI Cards)
•	Total Market Cap ($25T): Provides an immediate sense of the total scale of the data being analyzed.
•	Average P/E (24.81): A benchmark metric to evaluate the current market temperature.
•	EBITDA Count (505): Shows the depth of the data set (total number of companies or reporting segments).
2. Sector Performance Analysis
•	Market Size by Sector (Bar Chart): Uses a Top 5 filter to prevent visual clutter, focusing on the most influential sectors (e.g., Information Technology and Financials).
•	Average EBITDA by Sector (Treemap): A hierarchical view that uses area size to represent profitability. This allows for instant identification of the highest-earning sectors.
3. Valuation Deep-Dive
•	Multi-Metric Sector Comparison (Horizontal Bar Chart): Compares P/E, Price-to-Sales, and Price-to-Book ratios side-by-side.
o	Why Horizontal? This ensures that long sector names remain readable without overlapping, a key UI/UX improvement for professional reporting.
•	Earnings vs. Price Correlation (Scatter Plot): Maps sectors across two dimensions to find outliers (e.g., sectors with high market size but lower-than-average earnings).
Technical Implementation
•	Data Modeling: Implemented a star-schema-ready structure using a centralized financials table.
•	DAX Measures: Developed custom measures for averages and sums to ensure data accuracy across filtered contexts.
•	Dynamic Filtering: Integrated Top N filtering logic to prioritize high-value data points.
•	UI/UX Design: Applied a "High-Contrast Dark Mode" theme for reduced eye strain and a modern financial-tech aesthetic.
Future Enhancements
•	Time-Intelligence: Add Year-over-Year (YoY) growth metrics and sparklines to the KPI cards.
•	Weighted Averages: Transition from simple averages to Weighted Average P/E based on Market Cap for better financial accuracy.
•	Drill-Through: Implement a drill-through page to allow users to click a sector and see the individual companies driving those numbers.

