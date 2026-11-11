# 🗂️ Datasets

A catalogue of the datasets I've collected or used for projects. Small datasets are stored here directly. Larger ones have their own repo with an analysis notebook.

## Stored in this repo

| Folder | Rows | Description | Originally from |
|---|---|---|---|
| [`flight-prices/`](flight-prices) | 10,683 train / 2,671 test | Indian domestic flight fares (2019): airline, route, stops, duration, departure and arrival times, **price** (regression target) | Statistical Data Analysis course project |
| [`movie-ratings/`](movie-ratings) | 430k ratings · 1,000 movies | IMDb top-1000 movies with genres, votes and year, a 53-column engineered feature table, and user ratings | Reinforcement Learning course project (recommender) |
| [`nlp-preprocessing/`](nlp-preprocessing) | 14,247 | Semi-structured text records used for a data-cleaning and preprocessing exercise | NLP coursework |

## Datasets with their own project repo

| Repo | Data | Project |
|---|---|---|
| [IPL-data](https://github.com/vijay2834/IPL-data) | 756 matches, 179k deliveries | Powers the [CricUpbeat](https://github.com/vijay2834/CricUpbeat-Analysis) Streamlit dashboard |
| [Spotify-data](https://github.com/vijay2834/Spotify-data) | 42k tracks, 15 genres | Genre classification (70.5% accuracy) |
| [Fifa-19_dataset](https://github.com/vijay2834/Fifa-19_dataset) | 18k players × 89 attributes | Player market-value modelling |
| [Online-sale-excel](https://github.com/vijay2834/Online-sale-excel) | 541k invoice lines | RFM customer segmentation |
| [indian-currency-note-dataset](https://github.com/vijay2834/indian-currency-note-dataset) | 166 self-collected images | Banknote recognition (86% test accuracy) |
| [GeoApp](https://github.com/vijay2834/GeoApp) `Data/` | WRI Global Power Plant DB | Fly-ash source map |

## Quick load

```python
import pandas as pd
flights = pd.read_csv("flight-prices/Data_Train.csv")
ratings = pd.read_csv("movie-ratings/users_ratings.csv")
```
