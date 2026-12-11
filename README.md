# HashScope: Trend Analysis

HashScope collects posts from news sites, X (Twitter) and YouTube comments. It pulls out the main topics people talk about and looks at sentiment and trends. This was our team capstone project in late 2024. I cleaned up the repo in 2026.

## How it works

```
Google News ─┐
X / Twitter ─┼─► scraping ─► MySQL (Cloud SQL) ─► topic extraction (RAKE) ─► main_topics
YouTube    ──┘                                                                    │
                                                         trend prediction (LSTM) ◄┘
                                     sentiment · topic modelling (LDA) · word clouds
```

1. **Scraping**
   - Google News headlines by topic (`pygooglenews`).
   - Indonesian tweets on a keyword (`tweet-harvest`).
   - YouTube comments on a search term (YouTube Data API).
2. **Storage.** The scraped text goes into a MySQL database on Google Cloud SQL, with one table per source.
3. **Topic extraction.** RAKE pulls key phrases from every post. Phrases with a score above 10 are saved as topics, with their frequency.
4. **Trend prediction.** An LSTM trained on topic frequencies. This part is an experiment.
5. **Insights.**
   - Sentiment with NLTK VADER.
   - Topic modelling with LDA.
   - Word clouds of the most common words.

## Project structure

```
scraping/
  google_news.ipynb        headlines for one Google News topic
  x_tweets.ipynb           tweets with tweet-harvest, then insert into MySQL
  youtube_comments.ipynb   comments from videos that match a keyword
analysis/
  1_topic_extraction.ipynb       RAKE key phrases from all sources -> main_topics
  2_topic_trend_prediction.ipynb LSTM on topic frequencies
  3_sentiment_analysis.ipynb     VADER sentiment on YouTube comments
  4_topic_modelling.ipynb        LDA topics
  5_trend_wordcloud.ipynb        word cloud
data/                      scraped samples (news, tweets, YouTube comments)
```

## Run it

The notebooks were written for Google Colab.

1. Install the packages in `requirements.txt`.
2. Copy `.env.example` to `.env` and fill in your own YouTube API key, X auth token and database password. In Colab, the notebooks ask for them instead.
3. The analysis notebooks 3 to 5 run on the CSV files in `data/`. Notebooks 1 and 2 need the MySQL database.

## Team

- [Nathanael Steven Soetrisno](https://github.com/nathsteve13): X scraping, inserting data into the database, topic extraction with RAKE, topic trend prediction
- [mzidanatsal](https://github.com/mzidanatsal): web and news scraping, datasets
- [aqilarsul](https://github.com/aqilarsul): YouTube scraping, insight notebooks

## Tech

Python, pandas, NLTK, RAKE, gensim, scikit-learn, TensorFlow / Keras, MySQL on Google Cloud SQL, SQLAlchemy, Google Colab
