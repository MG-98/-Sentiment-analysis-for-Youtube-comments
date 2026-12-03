# YouTube Comment Analytics with PySpark

A big-data analytics project that uses the comments under a YouTube video to answer two questions:

1. **How positive are viewers about this video?** *Positivity* is the share of the video's comments that are classified as positive.
2. **Which categories does the video really belong to?** YouTube allows only one category per video, but the comments show a mix of topics. The model returns a probability distribution over all 13 categories, which a recommendation engine could use.

![Category distribution predicted from comments](images/category_distributions.png)

*Category distributions predicted from each video's comments. The political interview is clearly News & Politics, the cover song is Music, and the vlog is spread over Comedy, Film, Entertainment and People & Blogs.*

## Results

The numbers come from the original project README and the [business presentation](Youtube%20Analytics%20-business%20oritentation%20.pdf). The notebooks were saved without their outputs.

| Model | Data it was evaluated on | Accuracy |
|---|---|---|
| Sentiment: TF-IDF + logistic regression (positive/negative) | held-out **tweets** (1% test split of the labelled tweet corpus) | **79.6%** (train 79.7%) |
| Category: word counts + multinomial logistic regression (13 categories) | the training comments themselves (240k) | 83.0% |

**What the numbers do and do not show**
- The sentiment model was trained on labelled tweets and then applied to YouTube comments, for which no labels exist. 79.6% is therefore its accuracy on tweets, and the accuracy on YouTube comments is unknown.
- The category accuracy (83%) is measured on the training data. The notebook builds a held-out set but its result wasn't saved, so the true test accuracy is unknown.

**Positivity vs. likes:** videos with medium-to-high positivity (0.6–0.8) get the most likes on average, while videos at both extremes get very few. The relationship isn't linear, and likes depend on many other factors.

![Average likes per positivity level](images/pos.png)

## Pipeline

1. **Data collection** ([`YoutubeAnalytics-API.ipynb`](YoutubeAnalytics-API.ipynb)):
   - Video IDs come from two sources: the Kaggle dataset [*YouTube video statistics for 1 million videos*](https://www.kaggle.com/mattiazeni/youtube-video-statistics-1million-videos), and YouTube Data API v3 searches for about 133k videos, using WordNet nouns as search terms.
   - For each video, the API supplies its category, view/like/comment counts and comment threads.
2. **Sentiment model** ([`ML_Youtube_analytics.ipynb`](ML_Youtube_analytics.ipynb)):
   - Spark ML pipeline: tokenizer → CountVectorizer (65k vocabulary) → IDF → logistic regression, trained on the cleaned, labelled tweet corpus.
   - Comments are cleaned the same way (HTML, @mentions and URLs removed).
   - 250k comments are classified, and positivity is aggregated per video with RDD `reduceByKey`/`join`.
3. **Category model** ([`Category_distribution_.ipynb`](Category_distribution_.ipynb)):
   - Pipeline: tokenizer → CountVectorizer (3k vocabulary) → multinomial logistic regression on comments labelled with their video's category.
   - A video's category distribution is the average of the predicted probability vectors of its comments.

Everything ran on Spark (PySpark 2.4/3.0) on Google Colab.

## Limitations

- The sentiment model has to transfer from tweets to YouTube comments, which use different language and context. A model trained or fine-tuned on labelled comments would be more reliable.
- The category labels are noisy: every comment inherits its video's single category, even off-topic ones such as "first!".
- Bag-of-words models ignore word order and negation ("not good").

## Tech stack

PySpark (Spark ML pipelines, RDDs) · YouTube Data API v3 · Kaggle API · NLTK · BeautifulSoup · pandas · Matplotlib · Google Colab

*Built in 2021 as the final project of a big-data analytics course.*
