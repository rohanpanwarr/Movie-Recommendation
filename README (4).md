# Movie Recommendation System

A movie recommendation project built with Python and the MovieLens dataset. This notebook combines **content-based filtering** and **collaborative filtering** to find movies related to a selected title.

## Project Overview

The project uses two recommendation approaches:

1. **Content-based title matching:** cleans movie titles, converts them into TF-IDF features, and uses cosine similarity to find the closest title matches.
2. **Collaborative filtering:** finds users who rated a selected movie highly, collects other movies those users liked, and ranks recommendations against broader user-rating patterns.

An interactive search interface is built with `ipywidgets` inside Jupyter Notebook.

## Dataset

The notebook uses the MovieLens 25M dataset:

- `movies.csv` — movie IDs, titles, and genres (62,423 rows in the notebook output).
- `ratings.csv` — user IDs, movie IDs, ratings, and timestamps (25,000,095 rows in the notebook output).

Download the dataset from GroupLens: https://grouplens.org/datasets/movielens/25m/

The dataset is not included in this repository. Download and extract the CSV files separately.

## How It Works

### 1. Movie title preprocessing
A `clean_title()` function removes punctuation and special characters to make title matching more consistent.

### 2. TF-IDF vectorization
`TfidfVectorizer(ngram_range=(1, 2))` converts cleaned movie titles into TF-IDF feature vectors using unigrams and bigrams.

### 3. Cosine similarity
The notebook transforms the entered title and compares it with all movie-title vectors using cosine similarity, returning the closest title matches.

### 4. Collaborative filtering
For the selected movie, the notebook:
- Finds users who rated it above 4.
- Collects other movies those users rated above 4.
- Keeps candidates recommended by more than 10% of the similar-user group.
- Compares recommendation frequency with the broader user population.
- Ranks candidates using the ratio of these two percentages.

### 5. Interactive recommendations
An `ipywidgets.Text` input lets users type a movie title and view recommendations directly in Jupyter Notebook.

## Tech Stack

- Python, Pandas, NumPy
- Scikit-learn (TF-IDF and cosine similarity)
- Collaborative filtering
- IPython and ipywidgets
- Jupyter Notebook

## Project Structure

```text
movie-recommendation-system/
├── movies.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

## Getting Started

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd movie-recommendation-system
```

### 2. Create and activate a virtual environment (recommended)

**Windows**
```bash
python -m venv .venv
.venv\Scripts\activate
```

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Download the dataset

Download MovieLens 25M from GroupLens and extract `movies.csv` and `ratings.csv` into a local data folder.

### 5. Update dataset paths

The notebook currently uses local Windows file paths. Update both `pd.read_csv()` paths to match your dataset location. For example:

```python
movies = pd.read_csv("data/movies.csv")
ratings = pd.read_csv("data/ratings.csv")
```

### 6. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `movies.ipynb` and run the cells from top to bottom.

## Notes

- The full ratings file contains about 25 million rows and may require substantial RAM and processing time.
- Run notebook cells in order because later steps depend on variables created earlier.
- Interactive widgets require a Jupyter environment with `ipywidgets` support.
- Recommendations reflect patterns in the dataset and may not match every user's personal taste.

## Future Improvements

- Add genre-aware filtering and richer movie metadata.
- Improve title search with fuzzy matching and better ranking.
- Build a web interface using Streamlit.
- Optimize or cache recommendation calculations.
- Evaluate recommendation quality with ranking metrics.

