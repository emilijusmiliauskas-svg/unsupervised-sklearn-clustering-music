# Moosic — Can Unsupervised Learning Create Playlists from Audio Features?

A study applying K-Means, DBSCAN, and Agglomerative Clustering to 5,000+ Spotify songs to explore whether audio features alone can produce meaningful playlists.

**Short answer: not really.**

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3+-orange)
![Status](https://img.shields.io/badge/Status-Complete-green)

---

## Context

Moosic is a (fictional) startup that curates playlists by hand. As the catalogue grows, the team explores whether data science could automate the process. This notebook is the prototype — clustering songs by Spotify's numeric audio features and evaluating whether the resulting groups resemble playlists a human would create.

## Dataset

**5,235 songs** from the Spotify API, each described by 13 audio features:

| Feature | Type | Range | Description |
|---|---|---|---|
| danceability | float | 0–1 | How suitable for dancing |
| energy | float | 0–1 | Intensity and activity |
| key | int | 0–11 | Musical key (pitch class) |
| loudness | float | –60 to 0 dB | Overall loudness |
| mode | int | 0–1 | Major (1) or minor (0) |
| speechiness | float | 0–1 | Presence of spoken words |
| acousticness | float | 0–1 | Confidence the track is acoustic |
| instrumentalness | float | 0–1 | Likelihood of no vocals |
| liveness | float | 0–1 | Presence of live audience |
| valence | float | 0–1 | Musical positiveness |
| tempo | float | 0–214 BPM | Estimated tempo |
| duration_ms | int | 33k–3.8M | Track length in milliseconds |
| time_signature | int | 0–5 | Beats per bar |

The dataset auto-downloads from Google Drive when running the notebook.

## What's in the Notebook

### Pipeline
1. **Data loading & cleaning** — column normalization, duplicate detection, feature inspection
2. **Exploratory analysis** — distributions, correlation heatmap, quasi-categorical feature identification
3. **Feature selection & scaling** — comparison of 4 feature subsets × 3 scalers (Standard, MinMax, Robust)
4. **PCA** — explained variance analysis, loadings, component count selection
5. **K-Means** — elbow method, silhouette search (k=2–20), radar chart, t-SNE
6. **DBSCAN** — k-distance analysis, full parameter sweep (eps × min_samples)
7. **Agglomerative** — linkage comparison (ward/complete/average), dendrogram, radar chart
8. **Cross-method comparison** — ARI/NMI agreement, variance reduction analysis, distance heatmap
9. **Conclusions** — why audio features fail and what would work better

### Key Findings

- **Silhouette scores never exceed 0.36** for any practical cluster count — firmly in "weak structure" territory
- **No clear elbow** in inertia curves — no natural number of clusters
- **DBSCAN fails completely** — either one mega-cluster (90%+ of songs) or hundreds of fragments with most points as noise
- **Cross-method agreement is near-random** — K-Means vs DBSCAN ARI ≈ 0.008
- **Variance reduction is negative for tempo and duration** — clustering makes within-group diversity *worse*
- **Energy ↔ acousticness (r = –0.85)** dominates the feature space — most of the "clustering" is just splitting loud from quiet

### Why It Doesn't Work

Audio features capture low-level acoustic properties but miss genre, era, cultural context, and subjective mood — the things that actually define a playlist. Spotify's own recommendation system relies primarily on **collaborative filtering** (trained on ~700M user-generated playlists) rather than audio features alone.

## Repo Structure

```
moosic-clustering-study/
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
├── moosic_clustering_study.ipynb   # Main notebook
└── data/
    └── README.md                   # Data source info
```

## Getting Started

### Option 1: Google Colab (recommended)
1. Upload `moosic_clustering_study.ipynb` to [Google Colab](https://colab.research.google.com/)
2. Run all cells — the dataset downloads automatically from Google Drive

### Option 2: Local
```bash
git clone https://github.com/<your-username>/moosic-clustering-study.git
cd moosic-clustering-study
pip install -r requirements.txt
jupyter notebook moosic_clustering_study.ipynb
```

## Requirements

- Python 3.10+
- pandas, numpy
- scikit-learn
- matplotlib, seaborn
- plotly
- scipy

See `requirements.txt` for pinned versions.

## Techniques Demonstrated

| Technique | Purpose |
|---|---|
| StandardScaler / MinMaxScaler / RobustScaler | Feature normalization |
| PCA | Dimensionality reduction, noise filtering |
| K-Means | Centroid-based clustering |
| DBSCAN | Density-based clustering |
| Agglomerative Clustering | Hierarchical clustering |
| Silhouette / Calinski-Harabasz / Davies-Bouldin | Cluster evaluation metrics |
| t-SNE | 2D visualization of high-dimensional data |
| Radar charts (Plotly) | Cluster profile comparison |
| Dendrograms | Hierarchical merge visualization |
| ARI / NMI | Cross-method agreement |

## License

[MIT](LICENSE)
