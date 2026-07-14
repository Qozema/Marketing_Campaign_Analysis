# Marketing_Campaign_Analysis

# PROJECT OVERVIEW
This project focuses on cleaning, transforming, and analyzing a Marketing Campaign Analysis dataset using Python. The project demonstrates a complete data analytics workflow from raw data preprocessing to business insight generation.

# OBJECTIVES
• Clean and preprocess dirty sales data 
• Handle missing values 
• Correct inconsistent data types 
• Detect and handle outliers 
• Analyze sales performance 
• Identify revenue drivers 
• Visualize business insights

# DATASET FEATURES
The dataset contains: 
• CampaignID
• StartDate
• EndDate
• Channel
• Impressions
• Clicks
• Leads
• Conversions
• Cost_USD
• Revenue_USD
• ROI

# DATA CLEANING STEPS
• Checked data types using df.info().
• Converted StartDate and EndDate into datetime format.
• Checked for missing values.
• Removed duplicate records.
• Detected and treated outliers using the IQR method.
• Verified that all numeric variables contained valid values.
• Saved the cleaned dataset for Power BI visualization.

# FEATURE FORMULA
The following metrics were created:
Metric                             Formula
• CTR                           Clicks ÷ Impressions ×100
• Lead Conversion Rate          Leads ÷ Clicks ×100
• Customer Conversion Rate      Conversions ÷ Leads ×100
• Cost Per Click (CPC)          Cost_USD ÷ Clicks
• Cost Per Acquisition (CPA)    Cost_USD ÷ Conversions
• Campaign Duration             EndDate − StartDate

# KEY INSIGHT
The company should adopt a performance-based budgeting approach, prioritizing investment in campaigns that consistently deliver high revenue, strong ROI, and high conversion volumes. Campaigns with moderate performance should be optimized before receiving additional funding, while consistently underperforming campaigns should be discontinued or completely redesigned. This strategy will help maximize marketing efficiency and improve overall return on investment

# VISUALIZATION
The project includes:
• Bar charts 
• Pie charts 
• Box plots 
• Scatter plots 
• Interactive Plotly charts

# RESEARCH QUESTIONS
1. Which marketing channels deliver the highest ROI?
2. Which marketing channels are most effective at converting prospects into customers?
3. Does higher marketing spend result in higher revenue?
4. What factors have the greatest impact on campaign ROI?
5. At which stage of the marketing funnel do customers drop off the most?
6. Which campaigns should be scaled, optimized, or discontinued?

# RECOMMENDATIONS
1. Increase investment in high-performing channels while reviewing strategies used by lower-performing channels.
2. Prioritize investment in channels with consistently higher conversion rates and improve campaigns on lower-performing channels.
3. Focus on increasing budgets for campaigns that demonstrate both high revenue and high ROI instead of simply increasing overall marketing expenditure.
4. Focus on improving lead quality and conversions rather than simply increasing impressions.
5. Optimize campaigns at the stage with the highest drop-off through improved targeting, landing pages, or follow-up strategies.
6. Increase investment in high-performing campaigns, improve moderately performing campaigns, and discontinue campaigns that consistently underperform.


# CONCLUSION
This analysis identified the most effective marketing channels, evaluated campaign profitability, measured customer conversion across the marketing funnel, and highlighted the factors influencing ROI. The findings provide actionable recommendations that can help the organization allocate marketing budgets more effectively, improve campaign performance, and maximize return on investment.



