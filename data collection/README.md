Project 
title name
  Does Generative AI-Assisted Creation Generate Higher Audience Engagement for Professional Creators Than for Amateur Enthusiasts? Evidence from BiliBili’s First AI Creation Contest
Name Li Zhichao
Research question (one sentence)
  Does generative AI-assisted creation improve audience engagement on BiliBili, and does this effect differ between professional creators and amateur enthusiasts?
This dataset contains 698 video-level observations from BiliBili's first AI Creation Contest (January–March 2026):
  349 treatment videos — AI-assisted contest submissions
  349 control videos** — traditional videos matched by content tags and UP主 fan range
Collected via BiliBili's official open API (api.bilibili.com) using `bilibili-api-python`.
Data Collection
1. Install required packages:
pip install bilibili-api-python pandas aiohttp
2. Obtain BiliBili credentials:
 Log into bilibili.com
 Open Developer Tools → Application → Cookies → bilibili.com
 Copy `SESSDATA` and `bili_jct`
3. Open `code/data_collection.ipynb`
4. Replace `your_SESSDATA_here` and `your_bili_jct_here` with your credentials
5. Run all cells in order
Data Cleaning
1. Matching: Reconstructs 349 one-to-one pairs between AI contest videos and traditional control videos
2. Merging: Combines AI and control video data into a paired format
3. Date processing: Calculates `days_since_upload` based on collection date (May 14, 2026)
4. Log transformation: Applies `log(1+x)` transformation to all engagement metrics (views, likes, coins, comments, shares, favorites)
Data Analysis
1. Descriptive statistics and skewness analysis
2. Correlation matrix and heatmap visualization
3. Paired t-tests comparing AI vs. traditional videos
4. OLS regression for H1 and H2, including interaction term (AI_assisted × professional)
5. Robustness checks rate variables, month fixed effects, VIF, residual diagnostics
- BiliBili API has rate limits. The notebook uses delays between requests to avoid triggering anti-scraping measures(error -352).
- Some videos may be unavailable (deleted/privatized) and return error -404 or 62002.
- Due to API limitations, 250 out of 602 AI contest videos could not be matched to independent control videos.
