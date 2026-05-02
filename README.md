📊 E-commerce Funnel & Conversion Analysis

This project analyzes user behavior data to understand how customers move through an e-commerce funnel and identifies key drop-off points, high-performing channels, and optimization opportunities.

🚀 Objective

The goal of this project was to:

Analyze the user journey from product view → add to cart → purchase
Identify conversion bottlenecks and drop-off stages
Evaluate performance across channels, traffic sources, devices, and regions
Provide data-driven insights to improve lead generation and conversions
📂 Dataset
Dataset: retail_user_behavior_100k.csv
Total sessions analyzed: 18,000
Key columns:
event_type (view, add_to_cart, purchase, etc.)
timestamp_utc
channel
traffic_source
device_type
region
🔍 Funnel Analysis
Funnel Steps:
View
Add to Cart
Purchase
Results:
Step	Sessions	Conversion Rate	Drop-off Rate
View	18,000	100%	0%
Add to Cart	8,833	49.07%	50.93%
Purchase	4,203	23.35%	52.42%
Key Insight:
Significant drop-offs occur:
View → Add to Cart (~51%)
Add to Cart → Purchase (~52%)
📱 Channel Performance
Channel	Conversion Rate
App	26.74%
Mobile	22.37%
Web	20.98%
Insight:
App users show highest intent and engagement
🌐 Traffic Source Analysis
Source	Conversion Rate
Direct	25.54%
Email	24.95%
Referral	23.62%
Paid Search	23.21%
Organic	22.64%
Social	21.80%
Affiliate	21.62%
Insight:
High-intent sources (Direct, Email) outperform discovery channels
🌍 Demographic Insights
By Region:
Conversion rates range between 22.27% – 24.37%
Performance is relatively consistent globally
By Device:
Device	Conversion Rate
Android	24.56%
iOS	23.94%
Desktop	22.91%
Tablet	21.95%
Insight:
Mobile-first experience is critical
🛠️ Tech Stack
Python
Pandas
NumPy
Matplotlib / Seaborn
💡 Key Takeaways
Optimize Add-to-Cart experience to reduce friction
Improve Checkout flow to reduce abandonment
Focus on App channel growth
Invest more in Direct & Email marketing
Prioritize mobile optimization (Android & iOS)
