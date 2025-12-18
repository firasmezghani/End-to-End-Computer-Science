ChatGPT Sentiment & Engagement Analysis (B198)
=================================================

----------------------------------------------------------------------
PROJECT STRUCTURE
----------------------------------------------------------------------

.
├── .venv/                         (optional) Local Python virtual environment
├── data/
│   ├── raw/                       Raw/original datasets (as collected)
│   ├── processed/                 Cleaned datasets used by notebooks (CSV)
│   └── aggregated/                Aggregations created during analysis (CSV/Parquet)
├── notebooks/                     Jupyter notebooks (main workflow)

----------------------------------------------------------------------
DATA SOURCES (KAGGLE) + WHERE TO PLACE FILES
----------------------------------------------------------------------

Download the datasets from Kaggle, then place the original CSV files inside:

  data/raw/

Kaggle links:
1) Tweets on ChatGPT (Dataset C baseline raw)
   https://www.kaggle.com/datasets/manishabhatt22/tweets-onchatgpt-chatgpt

2) ChatGPT tweets for sentiment analysis 2024 (Dataset A / labeled)
   https://www.kaggle.com/datasets/hazickilham/chatgpt-tweets-for-sentiment-analysis-2024

3) Generative AI tweets (Dataset B)
   https://www.kaggle.com/datasets/arinjaypathak/generative-ai-tweets

Recommended file placement example (names can vary depending on Kaggle download):
  data/raw/
  ├── Tweets on ChatGPT.csv
  ├── chatgpt_tweets_for_sentiment_analysis_2024.csv
  └── generative_ai_tweets.csv



----------------------------------------------------------------------
NOTEBOOKS (MAIN WORKFLOW)
----------------------------------------------------------------------

Run notebooks in this order:

01_data_loading_and_cleaning.ipynb
- Loads raw datasets and produces cleaned versions in data/processed/.
- Normalizes key columns (date/time, text, likes, retweets, etc.).
- Output: cleaned CSV files used by later notebooks.

02_sentiment_modeling.ipynb
- Builds a sentiment classifier (TF‑IDF + Logistic Regression).
- Produces evaluation figures (e.g., confusion matrix, precision‑recall curves).
- Output: trained model artifacts (optional) and report figures.

03_trend_analysis.ipynb
- Trend analysis of tweet volume over time (daily + monthly).
- Engagement over time (likes + retweets aggregated by day/month).
- Output: report figures (trend lines, moving averages, peak annotations).

04_engagement_model.ipynb
- Predicts total engagement (likes + retweets) using simple text features:
  text_length, word_count, has_url, has_hashtag, has_media.
- Model: RandomForestRegressor
- Output: evaluation metrics + feature importance plot.

05_sentiment_engagement_integration.ipynb
- Combines sentiment predictions with trend/engagement analysis.
- Examples: sentiment distribution during peak attention vs rest, sentiment vs engagement.

----------------------------------------------------------------------
HOW TO RUN (QUICK)
----------------------------------------------------------------------

1) Open the project folder in Jupyter / VS Code.
2) Make sure the working directory is the project root (the folder that contains data/, notebooks/, models/).
   Example used in notebooks:
     os.chdir(r"C:\Users\<YOUR_USER>\Desktop\b198-chatgpt-sentiment")
3) Run notebooks in the order listed above.

- If you need to install packages:
  pip install pandas numpy matplotlib scikit-learn scipy
