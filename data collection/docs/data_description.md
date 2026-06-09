Data source: Bilibili.com
             API: BiliBili Official Open API (api.bilibili.com)

Collection method: API only
Time: Collection date: May 8–10, 2026. 
      Data time period: January 1 – March 31, 2026
Data overview:
  Number of observations 698 rows 
  variables 20 columns
  treatment: 349 AI contest videos
  control: 349 traditional videos
  professional creators: 593 
  Amateur enthusiasts: 105 videos
Variable descriptions:  
 Variable Name  Type  Description                      Example Value
 bvid	         str  BiliBili video ID (BV number)    BV1NMwuzdETP
 title           str  Video title                      暗区突围《理想国：异变》【B站AI创作大赛-开放赛道】
 views           int  Total view count                 309893
 likes           int  Total like count                 39721
 coins           int  Total coin count                 13670
 comments        int  Total comment count (reply)      1389
 shares          int  Total share count                4377
 favorites       int  Total favorite count             15018
 danmaku         int  Total danmaku count              959
 duration        int  Video duration in seconds        457
 pubdate         int  Publish date (UNIX timestamp)    1773576338
 tid             int  Zone/sub-zone ID                 0
 mid             int  UP主 user ID                     35947105
 author          str  UP主 display name                凌终饿鸟
 follower_count  int  UP主 follower count              16585
 total_videos    int  UP主 total uploaded videos       43
 archive_view    int  UP主 total video views           5330427
 avg_views      float UP主 average views per video     123963
 professional    int  1 = professional, 0 = amateur       1 
 treatment       int  1 = AI video, 0 = traditional video  1 
  
Any known data quality issues (missing values, duplicates, encoding issues)
Known Data Quality Issues
1. Unmatched AI videos: 250 out of 602 AI contest videos could not be matched with independent control videos due to search result overlap and API rate limiting.
2. Deleted/private videos: 2 control videos returned error 62002 (video unavailable) or -404 (not found) and were excluded.
3. Shared control videos: Some control videos were initially matched to multiple AI videos. Final dataset uses tag overlap scoring to select best 1:1 pairs.
4. Professional/amateur classification**: Based on two of three planned behavioral indicators (total_videos and avg_views). Monthly upload frequency could not be obtained due to API rate limiting.
5. Search API limit: BiliBili search API returns a maximum of approximately 1000 results per query. Actual contest submissions (8300+) exceed API retrieval capacity.
6. Missing zone names: Some videos lack zone/sub-zone information (tname field returned empty), using tid lookup via video_zone API as fallback.
