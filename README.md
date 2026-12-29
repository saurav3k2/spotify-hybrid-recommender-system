# Spotify hybrid song recommender

Enter a song and artist to find related tracks and listen to available previews. The [Streamlit app](app.py) combines track features with listening patterns when both are available. It takes a seed track as input and does not require a listener profile.

[Ranking code](hybrid_recommendations.py) · [Data pipeline](dvc.yaml) · [Container build](dockerfile) · [Smoke test](test_app.py)

## Try a recommendation

Choose a song and artist from the catalog, select 5, 10, 15 or 20 results and click **Get Recommendations**. The app lowercases both inputs and checks the pair against its tables.

| Where the track appears | How the app ranks candidates |
| --- | --- |
| Filtered listening catalog | Blends normalized content and collaborative similarity scores |
| Cleaned catalog only | Uses [content similarity](content_based_filtering.py) alone |
| Neither table | Try another title and artist from the catalog |

The **Diversity in Recommendations** slider changes the blend. At 5, each signal gets half the weight. At 8, content contributes 20% and listening patterns contribute 80%. The slider controls weights directly. Measuring diversity requires a separate evaluation.

## Run locally

Use Python 3.12 to match the container. Run commands from the repository root in a fresh virtual environment.

```bash
python -m pip install -r requirements.txt
```

**Prepare the data** using one of these paths.

- **Restore existing artifacts** with `dvc pull` if you have access to the configured remote.
- **Rebuild from source** by placing authorized copies of `Music Info.csv` and `User Listening History.csv` in `data/`, then running `dvc repro`.

The app loads data at startup. Check that these six files come from the same pipeline run before starting Streamlit or building the image.

| DVC stage | Files used by the app under `data/` |
| --- | --- |
| [data_cleaning](data_cleaning.py) | `cleaned_data.csv` |
| [transform_data](content_based_filtering.py) | `transformed_data.npz` |
| [interaction_data](collaborative_filtering.py) | `collab_filtered_data.csv`, `interaction_matrix.npz`, `track_ids.npy` |
| [transformed_filtered_data](transform_filtered_data.py) | `transformed_hybrid_data.npz` |

```bash
python -m streamlit run app.py --server.port 8000
```

Open [localhost:8000](http://localhost:8000). To find a valid pair for testing the hybrid path, run this in another terminal.

```bash
python -c "import pandas as pd; print(pd.read_csv('data/collab_filtered_data.csv', nrows=5)[['name','artist']])"
```

### Docker alternative

The image bundles the six generated files. Build it after data preparation.

```bash
docker build -f dockerfile -t spotify-hybrid .
docker run --rm -p 127.0.0.1:8000:8000 spotify-hybrid
```

## Verify the application

With the app running, execute `python -m pytest -q test_app.py`. The test waits 60 seconds and checks for HTTP 200. It does not exercise the ranking logic.

For a manual check, try the same track at slider positions 2 and 8. Inspect how the ranking changes, then try a track found only in the cleaned catalog to exercise the fallback.

## Measuring recommendation quality

A fair benchmark would hold out listening events before building the interaction matrix. For each eligible listener, use an earlier track as the seed and held-out tracks as relevant items. Compare content-only, collaborative-only and hybrid rankings on the same seeds and candidate pool.

Report Precision@10, Recall@10 and catalog coverage alongside the number of evaluated listeners. Report fallback frequency separately. No measured ranking advantage is claimed here.

## Author

[Saurav Kumar](https://github.com/saurav3k2)
