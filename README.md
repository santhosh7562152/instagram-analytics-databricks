# Instagram Analytics: Databricks Medallion Pipeline

An end-to-end analytics project on Databricks using the Bronze, Silver and Gold
medallion architecture, finished with an interactive dashboard.

## Data
8 CSV files of synthetic Instagram-style data: users, posts, likes, comments,
followers, reels, reel views and user activity (about 2.3 million rows in total).

## Architecture
CSV files → Bronze (raw Delta tables) → Silver (cleaned, typed, deduplicated)
→ Gold (report tables) → Dashboard

## Reports (10)
1. Post engagement rate
2. Top and bottom 10 posts
3. Content type performance
4. Best time to post (heatmap)
5. Hashtag performance
6. Follower growth trend
7. Monthly activity summary
8. Caption length and emoji analysis
9. Comment sentiment
10. Top commenters and audience activity

## Dashboard
![Overview](overview.png)
![Content](content.png)
![Timing and Audience](timing_audience.png)

## Key findings
- The dataset has 50,000 posts, 500,000 likes, 100,000 comments and 100,000 follows.
- The top 10% of commenters write about 36% of all comments.
- About 70% of comments are positive, 20% neutral and 10% negative.
- [Add one more finding from your Content page]

## Limitations
- The data is synthetic, so engagement rates are above 100% (very few followers per user).
- Captions contain no emojis, so the emoji comparison has a single group.
- Comment sentiment uses a keyword method, which suits the 10 fixed comment phrases.

## Tools
Databricks (Free Edition), PySpark, Delta Lake, Databricks SQL, AI/BI Dashboards

## Author
[Your name] | [LinkedIn profile link]
