# Six Weeks of Tweets

What were people tweeting about in the first weeks of COVID-19, how did it sound, and how far can the tools' answers be trusted?

This project follows about 45,000 English-language tweets from March 2 to April 14, 2020, from damaged raw text to topics, names and sentiment.

## What I found

- **The sentiment labels were probably made by a word list, not by people.** VADER, a ready-made word list, agrees with them on 95% of the tweets. A model trained on these labels reaches 80% accuracy on new tweets, but it learns to imitate the list, mistakes included.
- **The topics are practical:** groceries, prices, panic buying, online shopping, toilet paper. Two different methods agree on 78% of the tweets.
- **Sentiment rose only slightly over the six weeks,** and about 70% of the change is linked to one word: *panic*.

![Average sentiment and number of tweets per day](images/sentiment_over_time.png)

## How it was done

The work goes from text to numbers and then to questions. The tweets are repaired, cleaned and turned into two tables of word counts and scores. From there, each step asks one question: which words go together, what the topics are, who is mentioned, how it sounds.

Every step ends with a check, usually by reading the tweets behind the numbers. The test set stayed closed until the models were chosen, and was opened once.

## What is inside

- **[nlp_tweets_six_weeks.ipynb](nlp_tweets_six_weeks.ipynb):** the whole project, with the reasoning and a check after every step
- **[Universe NLP](https://katyamak.github.io/NLP_Tweets_Six_Weeks/universe-nlp/):** four interactive pages that show how the tools work and how one step led to the next

| Part | Steps | Tools |
|---|---|---|
| Prepare the text | repair broken characters, clean, lemmatize, vectorize | pandas, spaCy, NLTK, scikit-learn |
| Explore | word network, topics (NMF and KMeans), names | networkx, scikit-learn, spaCy |
| Sentiment | word list vs. labels, three classifiers, one final test | NLTK (VADER), scikit-learn |
| The story | sentiment over time, typical tweets (TextRank) | pandas, matplotlib, networkx |

## Data

The tweets are not in this repo. Download the two files from [Coronavirus tweets NLP](https://www.kaggle.com/datasets/datatattle/covid-19-nlp-text-classification) on Kaggle and put them here:

```
data/Corona_NLP_train.csv
data/Corona_NLP_test.csv
```

## Run it

```
pip install -r requirements.txt
python -m spacy download en_core_web_sm
python -m nltk.downloader punkt punkt_tab stopwords wordnet omw-1.4 vader_lexicon
jupyter lab
```

Final project for NLP Essentials (Edureka, on Coursera), December 2026.
