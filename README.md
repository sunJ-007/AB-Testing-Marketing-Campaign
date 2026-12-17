Digital Marketing A/B Testing & ROI Analysis: Facebook Ads vs. Google AdWords

A statistical and econometric marketing analytics project evaluating 1,000 paired daily ad campaigns (Dec 2021 – Dec 2024) across Facebook Ads and Google AdWords to determine which channel delivers superior conversion volume, click efficiency, and cost-effectiveness.

📌 Project Overview & Business Problem

Marketing teams must allocate digital ad spend toward channels that maximize customer conversions while maintaining predictable acquisition costs. This project uses statistical hypothesis testing, linear regression, and time-series analysis in Python to answer four core commercial questions:
1. Channel Effectiveness: Which platform generates statistically higher daily conversions and conversion rates?
2. Funnel Mechanics: Do higher daily ad clicks reliably drive higher daily conversions?
3. Temporal & Seasonal Patterns: Do Facebook ad conversions or acquisition costs fluctuate by month or day of the week?
4. Long-Term Spend Equilibrium: Do daily ad spend and conversion volume maintain a stable, cointegrated relationship over time?

🛠️ Tech Stack & Methodologies

• Language: Python 3.10
• Data Manipulation & Visualization: Pandas, NumPy, Matplotlib, Seaborn
• Statistical Testing: SciPy (scipy.stats.ttest_ind Welch's t-test, scipy.stats.pearsonr Pearson correlation)
• Predictive & Econometric Modeling: Scikit-Learn (LinearRegression, R² score, MSE), Statsmodels (coint Engle-Granger cointegration test)

📊 Platform Performance Comparison (n = 1,000 Paired Campaigns)


Metric (Daily Average)	Facebook Ads	Google AdWords	Key Comparison
Ad Views (Impressions)
	2,152.03	4,771.44	AdWords delivers 2.2x more reach/impressions.
Ad Clicks
	44.20	60.13	AdWords generates 36% more clicks per campaign.
Click-Through Rate (CTR)
	2.28%	1.28%	Facebook achieves a 1.78x higher CTR on views.
Ad Conversions
	11.98	5.93	Facebook produces 2.02x more conversions per day.
Conversion Rate (CVR)
	32.70%	10.81%	Facebook converts clicks at 3.0x the rate of AdWords.
Cost per Ad Spend ($)
	$156.61	$124.74	AdWords has a ~20% lower daily ad spend.
Cost per Click (CPC)
	$4.31	$2.27	AdWords traffic is nearly half the cost per click.


🔬 Statistical Hypothesis Tests & Modeling Results


1. Channel Conversion Superiority (Welch's Two-Sample t-Test)

• Hypotheses: \(H_0: \mu_{\text{FB}} \le \mu_{\text{AdWords}}\) vs. \(H_1: \mu_{\text{FB}} > \mu_{\text{AdWords}}\)
• Result: t = 40.26, p = 6.89 × 10⁻²³⁷ (p < 0.05)
• Conclusion: Rejected the null hypothesis. Facebook Ads delivers a statistically significant higher number of conversions (11.98 vs. 5.93 daily conversions) than Google AdWords.

2. Click-to-Conversion Correlation & Linear Regression

• Pearson Correlation:
	• Facebook Clicks vs. Conversions: r = -0.0050 (p = 0.8743)
	• AdWords Clicks vs. Conversions: r = 0.0042 (p = 0.8954)
• OLS Linear Regression (Facebook Clicks → Conversions): R² = 0.0%, MSE = 18.46 (predicting ~11.97 conversions regardless of click volume).
• Conclusion: Neither platform shows a statistically significant linear relationship between daily clicks and conversions. Buying higher click volume alone does not guarantee more conversions—audience targeting, ad creative, and offer quality are the true conversion levers.

3. Temporal & Seasonality Analysis (Monthly & Day-of-Week)

• Day-of-Week Stability (Mon–Sun): Total conversions remain evenly distributed across all seven days of the week with no weekend drop-off.
• Monthly Normalization (Jan–Dec): Normalizing by daily average (.mean()) removes unequal multi-year day-count distortions (e.g., July appearing 3 times across 2.74 years) and confirms steady output at ~12 conversions/day year-round.
• Monthly Cost per Conversion (CPA): Normalized monthly acquisition cost (Total Spend / Total Conversions) remains stable across all 12 months without major seasonal price spikes.

4. Long-Term Spend Equilibrium (Engle-Granger Cointegration Test)

• Result: Test Statistic = -31.6809, p = 0.0000 (p < 0.05)
• Conclusion: Both daily ad spend and daily conversions fluctuate around constant, stationary averages without drifting apart over the 3-year period, confirming predictable long-term unit economics.

💡 Strategic Marketing Recommendations

1. Prioritize Facebook Ads for Conversion Volume: Allocate primary acquisition budget to Facebook Ads, which converts at 3x the rate (32.70%) and doubles daily conversion output compared to AdWords.
2. Optimize for Conversion Quality Over Raw Clicks: Because click volume has zero linear correlation (r ≈ 0) with conversions, shift campaign bidding strategies from Maximize Clicks to Maximize Conversions / CPA targets and focus on creative/audience testing.
3. Maintain an "Always-On" Budget Schedule: With flat performance across all days of the week and months of the year, maintain continuous daily budgets rather than pausing weekend ads or over-indexing on perceived seasonal peaks.
