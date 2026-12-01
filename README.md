# WatchNext

**Understanding movies beyond a single rating.**

WatchNext is an interactive data story about what makes audiences love a movie, and what else they might love next. It combines MovieLens 32M ratings with TMDB metadata, credits and reviews, and presents them through five linked D3.js visualizations.

🎬 **Live site:** https://blackcatyu.github.io/WatchNext
📄 **Final report:** https://blackcatyu.github.io/WatchNext/report.html ([Markdown version](FINAL_REPORT.md))

![Movie Universe](docs/report-assets/viz1.png)

## Research questions

1. How do genre reception and audience voting activity change over time?
2. Which movies attract similar audiences? If viewers like one movie, what else are they likely to enjoy?
3. How do ratings differ from audience attention and written-review tone?
4. Which actor–director partnerships recur, and what do individual careers reveal about genre experience, reception and commercial scale?

## Visualizations

| View | What it shows | Page |
|---|---|---|
| **Movie Universe** | 2,759 movies with MovieLens ratings placed by audience overlap (Jaccard + UMAP), plus 155 without audience data placed by content similarity; colored by genre or decade | [viz1.html](https://blackcatyu.github.io/WatchNext/viz1.html) |
| **Audience Network** | Closest audience neighbors of one selected movie, with shared genres, people and keywords | [viz1.html#movie=287699](https://blackcatyu.github.io/WatchNext/viz1.html#movie=287699) |
| **Performance & Discussion Scatterplot** | Rating vs. era-adjusted discussion or review sentiment; bubble size = revenue | [viz2.html](https://blackcatyu.github.io/WatchNext/viz2.html) |
| **Collaboration Network** | 318 actors and directors linked by repeat collaborations, with a Career Timeline and Genre Profile for each person | [viz3.html](https://blackcatyu.github.io/WatchNext/viz3.html) |
| **Genre Ratings Heatmap** | 13 genres × 2016–2026 by weighted rating, vote count or movie count | [viz4.html](https://blackcatyu.github.io/WatchNext/viz4.html) |

The homepage ties these together as a four-chapter story, following *Oppenheimer* through each view.

## Key findings

- **Acclaim ≠ attention.** Across 2016–2025, Animation has the highest weighted rating (7.47), while Action draws the most votes (~2.05M) at a lower 6.98.
- **Audiences cluster by era and genre.** 77.1% of audience neighbors share a release decade and 90.0% share at least one genre.
- **Ratings, discussion and review tone diverge.** *The Hunt* is rated 8.1 but out-discussed by 90% of its peers; *Suicide Squad* is rated 5.9 but more discussed than 97%.
- **Creative partnerships recur.** Bill Murray and Wes Anderson share eight films, the strongest pair in the network.

## Data

| Source | Contents |
|---|---|
| [MovieLens 32M](https://grouplens.org/datasets/movielens/32m/) | 32M ratings and 2M tags from 200,948 users (1995–Oct 2023) |
| [TMDB API](https://developer.themoviedb.org/) | Genres, release dates, ratings, vote counts, budget, revenue, cast, directors, keywords, reviews |

After cleaning, matching and deduplication, the final dataset has **2,914 movies** (1,998 historical + 916 recent) and **11,481 reviews**. See [data/README.md](data/README.md) for the full pipeline and a file-by-file reference.

## Tech stack

- **Data pipeline:** Python, pandas, NumPy, scikit-learn (TF-IDF), UMAP, NetworkX, Hugging Face Transformers (`siebert/sentiment-roberta-large-english`)
- **Front end:** HTML, CSS, JavaScript, D3.js v7 (Canvas for the Movie Universe, SVG elsewhere)
- **Hosting:** GitHub Pages (served from `docs/`)

## Repository structure

```
WatchNext/
├── docs/                 # The website (GitHub Pages root)
│   ├── index.html        # Story homepage
│   ├── viz1–4.html       # Standalone visualization pages
│   ├── report.html       # Final report
│   ├── js/               # D3 visualization code
│   ├── css/              # Shared styling
│   └── data/             # Pre-exported JSON for each view
├── src/                  # Python data pipeline and JSON exporters
├── data/
│   ├── processed/        # Cleaned and merged datasets (committed)
│   └── raw/              # Raw downloads (gitignored)
├── tests/                # Node tests for interaction logic
├── sketches/             # Early design sketches
└── FINAL_REPORT.md       # Project report
```

## Running locally

### View the website

The pages load JSON with `fetch`, so serve `docs/` over HTTP rather than opening the files directly:

```bash
cd docs
python -m http.server 8000
# open http://localhost:8000
```

### Run the tests

Requires Node.js 18+ (uses the built-in test runner):

```bash
node --test tests/*.test.js
```

### Rebuild the data (optional)

The processed data and exported JSON are already committed, so this is only needed to regenerate them.

1. Install dependencies (a GPU is recommended for the sentiment step; install the matching PyTorch build from [pytorch.org](https://pytorch.org/get-started/locally/)):
   ```bash
   pip install -r requirements.txt
   ```
2. Download MovieLens 32M into `data/raw/` (see [data/README.md](data/README.md)).
3. Create a `.env` file with your TMDB key:
   ```
   TMDB_API_KEY=your_key_here
   ```
4. Run the pipeline in order:
   ```bash
   python src/clean_movielens.py
   python src/fetch_tmdb.py
   python src/fetch_tmdb_recent.py
   python src/merge_candidates.py
   python src/analyze_reviews.py
   python src/export_viz1_explorer.py
   python src/export_viz1_universe.py
   python src/export_viz2_scatter.py
   python src/export_viz3_network.py
   python src/export_viz4_heatmap.py
   ```

## Limitations

- The dataset favors popular titles with many MovieLens ratings or TMDB votes.
- MovieLens ratings end in October 2023. The 155 movies without usable MovieLens audience data (mostly 2023–2026 releases) are placed by content similarity rather than audience overlap.
- TMDB vote count reflects activity on one platform, not total popularity.
- Many films have few reviews, and sentiment models can misread dark subject matter.

## Team Contributions

Developed by **blackcatyu (Muyu)** and **Jiaxuan Mao** for STATS 401 at Duke Kunshan University, Fall 2026.

- **Jiaxuan Mao:** TMDB API data acquisition and preprocessing, including movie metadata, cast, directors, keywords, and audience reviews; development of the Actor–Director Collaboration Network, Career Timeline, Genre Profile, and Genre Ratings Heatmap; calculation of vote-weighted ratings and genre-by-year statistics; implementation of interactive filtering, visual highlighting, animated transitions, and linked views; overall website layout, visual styling, and A1 poster design.

- **blackcatyu (Muyu):** MovieLens and TMDB data processing and integration, audience similarity analysis, review sentiment analysis, and keyword extraction; development of the Movie Universe, Audience Network, and Performance & Discussion Scatterplot; homepage storytelling and interactive annotations.

Both contributed to project conceptualization, research question formulation, system integration, debugging, result interpretation, documentation, and presentation.

## Acknowledgments

- This product uses the TMDB API but is not endorsed or certified by TMDB.
- Rating data from [MovieLens](https://grouplens.org/datasets/movielens/) by GroupLens Research.
- Review sentiment was scored with [SiEBERT](https://huggingface.co/siebert/sentiment-roberta-large-english) (`siebert/sentiment-roberta-large-english`) by Hartmann et al., via Hugging Face Transformers.
