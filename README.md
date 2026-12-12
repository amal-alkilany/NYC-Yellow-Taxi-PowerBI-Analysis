🚕 NYC Yellow Taxi Trips Analysis (2019–2020) | Power BI Dashboard


📌 Project Overview

An end-to-end Business Intelligence and Data Visualization project analyzing the impact of the 2020 lockdowns on New York City Yellow Taxi trips and revenue compared to 2019 (based on a 1-in-500 sample dataset). The report uncovers demand shifts across neighborhoods and airports and provides actionable operational recommendations for fleet owners.

🖼️ Dashboard Preview


1. Overview Page
   
![Overview Dashboard](Overview.PNG)


3. Places Analysis Page

![Places Dashboard](Places.PNG)


4. Executive Story & Recommendations

![Story Dashboard](Story.PNG)


🛠️ Tools & Technical Skills Used

• Power BI Desktop & Power BI Service (Report Design, Custom Tooltips, Publishing & Governance)
• Power Query (ETL): Data cleaning, filtering, type casting, and building dimension tables
• Data Modeling: Star Schema architecture (trips fact table connected to zones, payment_types, rate_codes, and dates dimension tables)
• DAX (Data Analysis Expressions): Time intelligence, dynamic ratios, and inactive relationship handling

🧹 Data Preparation & ETL (Power Query)

Applied structured data cleaning rules to ensure data accuracy, reducing the dataset to 217,338 clean rows:
1. Date Filtering: Retained valid trips strictly within the 2019–2020 period (217,908 rows).
2. Logical Validation: Filtered out invalid records where drop-off occurred before pick-up (217,868 rows).
3. Financial Integrity: Removed negative fare/total amounts while retaining valid zero-distance canceled trips (217,338 rows).
4. Dimension Modeling: Created and formatted clean dimension tables (dates, zones, payment_types, rate_codes) with proper sorting (month_no) and hidden foreign keys.

📐 Key DAX Measures Built

• Trips = COUNTROWS(trips)
• Revenue = SUM(trips[total_amount])
• Average per Trip = DIVIDE([Revenue], [Trips])
• Trips LY = CALCULATE([Trips], SAMEPERIODLASTYEAR(dates[date]))
• Trips YoY % = DIVIDE(([Trips] - [Trips LY]), [Trips LY])
• Revenue YTD = TOTALYTD([Revenue], dates[date])
• % of Trips = DIVIDE([Trips], CALCULATE([Trips], REMOVEFILTERS(zones)))
• Dropoff Trips = CALCULATE([Trips], USERELATIONSHIP(trips[DOLocationID], zones[LocationID]))
• Card Tip % = CALCULATE(DIVIDE(SUM(trips[tip_amount]), SUM(trips[fare_amount])), payment_types[payment_name] = "Credit card")

💡 Key Insights & Business Recommendations

• Severe 2020 Contraction: Overall taxi trips fell by 71.1% in 2020, hitting a low of -96.6% in April before recovering partially through December.
• Airports vs. Manhattan: Airport trips dropped by ~80% (e.g., JFK sample trips fell from 5,379 to 1,147), whereas residential areas in Manhattan remained the primary source of demand.
• Actionable Strategy: Reallocate active taxis from airports toward high-demand Manhattan neighborhoods, reduce fleet shifts during slow hours to cut operating costs, and encourage credit card payments to maximize driver tip earnings (~23.4%).
