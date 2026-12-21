![Crime Vision — Explore incident patterns across Indian cities.](banner.svg)

![Python](https://img.shields.io/badge/Python-11223c?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-174c69?logo=fastapi&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-11223c?logo=xgboost&logoColor=white)
![Folium](https://img.shields.io/badge/Folium-174c69?logo=folium&logoColor=white)

**[Dashboard](frontend/index.html)** · [API](backend/main.py) · [Model training](backend/train_model.py) · [Clustering](backend/hotspot.py)

Crime Vision explores where and when incidents were recorded. It combines a map, time-based charts and a crime category classifier. The browser includes sample data, so you can explore the interface without training a model.

## Explore the dashboard

From the repository root, run the following command and open [localhost:8080](http://localhost:8080/).

~~~bash
python -m http.server 8080 --bind 127.0.0.1 --directory frontend
~~~

Compare the busiest hours with the clusters on the map. The [browser client](frontend/script.js) checks for an API on port 8000 and falls back to embedded data. A populated chart alone does not confirm a live connection.

| Question | Method | API route |
| --- | --- | --- |
| When do incidents occur? | Hour, weekday and month summaries | `/temporal`, `/stats` |
| Where do reports cluster? | K-Means centers and DBSCAN density clusters | `/hotspots`, `/map` |
| Which category fits these inputs? | XGBoost using location and time | `POST /predict` |
| Which attributes occur together? | [Apriori association rules](backend/apriori.py) | `/rules` |

## Preparing the backend

In an active Python virtual environment, install the requirements and XGBoost, which the training script imports separately.

~~~bash
python -m pip install -r requirements.txt xgboost
~~~

The checkout omits the data directory and trained artifacts. Before attempting an API run, reconcile these inputs under `data/`.

- [Conversion](backend/dataconvert.py) uses a machine-specific input path. Update it for your CSV and place its output at `data/converted_dataset.csv` for training.
- The API reads `crime_dataset.csv`. The hotspot module expects `crime_dataset_metropolitan_city.csv`. Check column names and coordinates for each input.
- Run `python backend/train_model.py` to produce the model, feature list and label encoder for [inference](backend/predict.py).
- The API mounts the frontend at `/` before its handlers. Resolve that route overlap and the working-directory paths before relying on the endpoints above.

## Data and interpretation

Candidate sources include [Indian Crimes](https://www.kaggle.com/datasets/sudhanvahg/indian-crimes-dataset), [NCRB tables](https://www.kaggle.com/datasets/rajanand/crime-in-india) and [OpenCity](https://data.opencity.in/dataset?tags=Crime). Aggregated state totals cannot substitute for geolocated incident records.

Recorded incidents reflect reporting and collection practices. The classifier estimates a category given an input, not the probability that a crime will occur. Keep the project for exploratory analysis.

**Roadmap** · GeoJSON overlays, time-series evaluation and PostGIS support.

**License** · MIT, as stated in the original project documentation.

<!-- Repository listing refresh. -->
