# Feature 3 – Generative Future Crop Visualization (Flask)

This is a standalone implementation of **Feature 3: Generative Future Crop Visualization**
with a Flask UI. It is designed so you can plug it into your larger `agro_features_suite`
as a separate microservice or as a blueprint.

## What it does (offline-ready)

- Generates synthetic NDVI/EVI series for a region.
- Generates synthetic weather forecast and soil/terrain profiles.
- Uses a temporal forecaster stub to create:
  - Growth stage timeline
  - Yield index
  - Stress risk
- Uses a MuZero-style RL stub for crop rotation optimization.
- Uses matplotlib to create a multi-panel figure:
  - Historical NDVI/EVI
  - Forecast growth trajectory
  - Rotation health per season
  - Scenario + metrics + crop suggestions
- Exposes a Flask UI for:
  - Inputting region, crop, seasons, scenario
  - Supplying crop rotation inline or via CSV
  - Viewing images and tabular outputs

## Running locally

```bash
cd feature3_future_crop
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Then open `http://localhost:5003` in your browser.

## Integration tips

- Import `create_app` into a larger Flask or FastAPI project.
- Replace synthetic data loaders in `models/data_loader.py` with real sources:
  - Landsat / MODIS NDVI/EVI
  - Open-Meteo API client
  - Copernicus soil/terrain rasters
  - Ag Data Commons datasets
- Replace the stubs in:
  - `TemporalForecaster` with TFT / Informer models.
  - `CropRotationOptimizer` with a real MuZero / RL agent.
  - `CropImageGenerator` with GAN / diffusion outputs instead of matplotlib-only plots.
