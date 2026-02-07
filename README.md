# EarthLens 🌍

An Earth-Observation Machine Learning system that analyzes satellite imagery to extract land insights, remove cloud obstructions, and detect changes over time.

## Features (Planned)

- **Land-Use Classification** — Classify satellite images into Water, Urban, Forest, Agriculture
- **Cloud Masking** — Detect and remove cloud regions from satellite imagery
- **Change Detection** — Compare satellite images across time to detect land changes

## Tech Stack

- Python 3.13
- PyTorch
- FastAPI
- OpenCV, NumPy, Pandas, Scikit-learn

## Project Structure

```
earth-lens/
├── data/               # Raw and processed datasets
├── data_pipeline/      # Ingestion, preprocessing, validation
├── models/             # Classification, segmentation, change detection
├── experiments/        # Experiment logs and tracking
├── api/                # FastAPI deployment
├── notebooks/          # Exploration and analysis
├── configs/            # Training and model configs
├── tests/              # Unit and integration tests
├── utils/              # Shared utilities
└── README.md
```

## Status

🚧 Project setup — under active development.
