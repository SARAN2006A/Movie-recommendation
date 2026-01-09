# Movie Recommendation — TMDB Explorations

Small workspace for exploring simple movie-recommendation ideas using a TMDB dataset.

Contents

- `Main.ipynb` — interactive notebook for experiments and analysis.
- `top10K-TMDB-movies.csv` — dataset containing movie metadata (10k+ rows).

Quick start

1. Create and activate a virtual environment (Windows):

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install pandas scikit-learn jupyter
```

2. Open the notebook:

```powershell
jupyter notebook Main.ipynb
```

Notes

- If you add large datasets or trained models, consider placing them in a `data/` or `models/` folder and adding those to `.gitignore`.
- Add a `requirements.txt` if you want reproducible installs.

License & contribution

- This is a personal project; feel free to open issues or submit PRs with improvements.
