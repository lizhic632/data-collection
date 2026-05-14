Project title name
  Does Generative AI-Assisted Creation Generate Higher Audience Engagement for Professional Creators Than for Amateur Enthusiasts? Evidence from BiliBili’s First AI Creation Contest
Name Li Zhichao
Research question (one sentence)
  Does generative AI-assisted creation improve audience engagement on BiliBili, and does this effect differ between professional creators and amateur enthusiasts?
This dataset contains 702 video-level observations from BiliBili's first AI Creation Contest (January–March 2026):
  352 treatment videos — AI-assisted contest submissions
  350 control videos** — traditional videos matched by content tags and UP主 fan range
Collected via BiliBili's official open API (api.bilibili.com) using `bilibili-api-python`.
How to Run
1. Install required packages:
pip install bilibili-api-python pandas aiohttp
2. Obtain BiliBili credentials:
 Log into bilibili.com
 Open Developer Tools → Application → Cookies → bilibili.com
 Copy `SESSDATA` and `bili_jct`
3. Open `code/data_collection.ipynb`
4. Replace `your_SESSDATA_here` and `your_bili_jct_here` with your credentials
5. Run all cells in order

- BiliBili API has rate limits. The notebook uses delays between requests to avoid triggering anti-scraping measures(error -352).
- Some videos may be unavailable (deleted/privatized) and return error -404 or 62002.
- Due to API limitations, 250 out of 602 AI contest videos could not be matched to independent control videos.