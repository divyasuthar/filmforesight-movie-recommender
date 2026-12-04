# filmforesight-movie-recommender
Content based Netflix movie and TV show recommender using TF-IDF and cosine similarity, with data cleaning and visual analysis.

## What it does
- Cleans a dataset of 8,800+ Netflix titles (fills missing values, standardizes text).
- Explores the data with bar charts, pie charts, word clouds and a map (genres, countries, release years, ratings, durations).
- Combines each title's type, director, cast, genres, rating and description into text, converts it to TF-IDF features, and compares titles with cosine similarity.
- Lets you type a title and get similar movies and TV shows, using an interactive widget.

Example: searching for "Chappie" returns District 9, Real Steel, Hardcore Henry and A Monster Calls.

## Tools
Python, Pandas, NumPy, Scikit-learn (TF-IDF, cosine similarity), Plotly, Matplotlib, WordCloud, ipywidgets

## How to run
1. Download the Netflix Movies and TV Shows dataset from Kaggle and save it as `netflix_data.csv` in the same folder as the notebook.
2. Install the libraries: `pip install pandas numpy scikit-learn plotly matplotlib wordcloud ipywidgets`
3. Open the notebook in Jupyter and choose Restart and Run All.
