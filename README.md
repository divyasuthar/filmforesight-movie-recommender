# FilmForesight: Netflix Movie and TV Show Recommender

You type in a movie or TV show, and this notebook suggests similar ones from the Netflix catalog.

## What I did
- Cleaned a dataset of 8,800+ Netflix titles. I filled in missing values and made the text consistent.
- Looked at the data with bar charts, pie charts, word clouds and a map (genres, countries, release years, ratings, durations).
- Put each title's type, director, cast, genres, rating and description together into one piece of text.
- Turned that text into numbers with TF-IDF, then used cosine similarity to find the titles that are closest to the one you pick.
- Added a small widget so you can type a title and see the suggestions.

Example: searching for "Chappie" gives District 9, Real Steel, Hardcore Henry and A Monster Calls.

## How I checked it
I tried it on a set of sample titles and looked at whether the suggestions made sense. I did not measure it with a score, so I can't say how accurate it is in numbers.

## Tools
Python, Pandas, NumPy, Scikit-learn (TF-IDF, cosine similarity), Plotly, Matplotlib, WordCloud, ipywidgets

## How to run
1. Download the Netflix Movies and TV Shows dataset from Kaggle and save it as `netflix_data.csv` in the same folder as the notebook.
2. Install the libraries: `pip install pandas numpy scikit-learn plotly matplotlib wordcloud ipywidgets`
3. Open the notebook in Jupyter and choose Restart and Run All.
