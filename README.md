# 🎧 Spotify Hybrid Recommender System

**An end-to-end, production-style music recommendation engine — from raw data to a CI/CD-automated, blue-green deployment on AWS.**

[![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)](https://www.python.org/)
[![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?logo=docker)](https://www.docker.com/)
[![DVC](https://img.shields.io/badge/DVC-Data%20Versioning-945DD6?logo=dvc)](https://dvc.org/)
[![CI/CD](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?logo=githubactions)](https://github.com/features/actions)
[![AWS](https://img.shields.io/badge/AWS-CodeDeploy%20%7C%20Blue--Green-FF9900?logo=amazonaws)](https://aws.amazon.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 📌 Overview

This project builds a **hybrid music recommendation system** — combining **content-based filtering** and **collaborative filtering** into a single weighted model — and takes it all the way through a real **MLOps lifecycle**: data versioning, distributed processing, containerization, automated CI/CD, and a **zero-downtime blue-green deployment** on AWS.

It's designed to mirror how recommender systems are actually shipped at streaming companies (Spotify, YouTube Music, etc.): personalized, diverse, and continuously deployable.

**Business problem it solves:** generic, non-personalized recommendations hurt user engagement and retention. This system increases relevance and diversity of suggestions by blending *what a song sounds like* (content) with *how users actually interact with songs* (behavior).

---

## 🧠 Recommendation Approach

The system was built in three progressive phases, each addressing a limitation of the previous:

| Phase | Approach | Limitation it solves |
|-------|----------|----------------------|
| **I** | **Content-Based Filtering** — vectorizes song metadata (tags, artist, danceability, tempo, valence, key) and ranks similarity using **cosine similarity** | Cold-start friendly, but recommendations can feel repetitive ("more of the same") |
| **II** | **Collaborative Filtering** — models user–item interactions at scale using **Dask** (parallelized DataFrames/Arrays across a client–scheduler–worker architecture) for distributed computation | Captures behavioral patterns, but suffers from sparsity/cold-start for new songs |
| **III** | **Hybrid Model** — weighted ensemble: `Recommendation = α₁·(Content-Based) + α₂·(Collaborative Filtering)` | Combines both signals to boost personalization *and* diversity, improving user engagement and retention |

**Why Dask?** The collaborative filtering stage needed to scale beyond a single machine's memory/CPU. Dask mirrors the familiar Pandas/NumPy API while parallelizing computation across cores and clusters via task graphs — enabling the pipeline to handle large interaction matrices without a full rewrite into a distributed framework like Spark.

---

## 🏗️ System Architecture & Pipeline

```
Raw Data → EDA → Data Cleaning → Feature Transformation
                                          │
                  ┌───────────────────────┼───────────────────────┐
                  ▼                                                ▼
      Content-Based Filtering                          Collaborative Filtering
   (TF-IDF / vectorization + cosine sim)              (Dask-based interaction matrix)
                  │                                                │
                  └───────────────────────┬────────────────────────┘
                                           ▼
                                Hybrid Recommender
                          (weighted ensemble: α₁·CB + α₂·CF)
                                           │
                                           ▼
                                    Flask Web App
                                           │
                                           ▼
                         Docker Image → DVC-tracked artifacts
                                           │
                                           ▼
                    GitHub Actions CI → Build & Push to Amazon ECR
                                           │
                                           ▼
                AWS CodeDeploy → Blue-Green Deployment (EC2 / ALB)
```

**Key engineering pieces:**
- **`data_cleaning.py`** — handles missing values, deduplication, and standardization of raw song/interaction data
- **`transform_filtered_data.py`** — feature engineering and transformation for downstream models
- **`content_based_filtering.py`** — metadata vectorization + cosine similarity engine
- **`collaborative_filtering.py`** — Dask-powered interaction-matrix pipeline
- **`hybrid_recommendations.py`** — weighted fusion of both recommenders
- **`app.py`** — Flask application serving recommendations through a web interface
- **`test_app.py`** — automated tests run in the CI pipeline
- **DVC (`dvc.yaml`, `dvc.lock`, `.dvc/`)** — versions large data/model artifacts and defines a reproducible pipeline DAG, with a remote storage backend wired into CI
- **`dockerfile`** — containerizes the app for consistent, portable deployment; images are tagged (via MLflow-informed versioning) for traceability across environments
- **`.github/workflows/`** — CI pipeline that lints/tests code, builds the Docker image, and triggers deployment
- **AWS CodeDeploy (Blue-Green)** — traffic is shifted from the "blue" (current) environment to the "green" (new) environment only after health checks pass, enabling **zero-downtime releases and instant rollback**

---

## 📊 Evaluation

Recommendation quality was assessed using standard **ranking and relevance metrics** for recommender systems (e.g., precision/recall@k, coverage, and diversity of recommendations) to validate that the hybrid approach outperformed either standalone method — the core justification for moving from Phase I/II to Phase III.

---

## 🛠️ Tech Stack

| Layer | Tools |
|---|---|
| **Language** | Python 3.10 |
| **Data Processing** | Pandas, NumPy, Dask (distributed/parallel computing) |
| **ML / Similarity** | Scikit-learn (TF-IDF, cosine similarity) |
| **Data Versioning** | DVC + remote storage |
| **Experiment Tracking** | MLflow |
| **Backend / Serving** | Flask |
| **Containerization** | Docker |
| **CI/CD** | GitHub Actions |
| **Cloud & Deployment** | AWS (EC2, ECR, CodeDeploy, Application Load Balancer) — Blue-Green strategy |

---

## 🚀 Getting Started

```bash
# Clone the repo
git clone https://github.com/saurav3k2/spotify-hybrid-recommender-system.git
cd spotify-hybrid-recommender-system

# Set up environment
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt

# Pull versioned data via DVC
dvc pull

# Reproduce the full pipeline (cleaning → transform → CB/CF → hybrid)
dvc repro

# Run the app locally
python app.py
```

**Run with Docker:**
```bash
docker build -t spotify-hybrid-recommender .
docker run -p 5000:5000 spotify-hybrid-recommender
```

---

## 📁 Project Structure

```
├── .github/workflows/       # CI/CD pipeline definitions
├── .dvc/                    # DVC configuration and remote storage metadata
├── data/                    # DVC-tracked datasets and pipeline artifacts
├── app.py                   # Flask application entry point
├── data_cleaning.py         # Data cleaning stage
├── transform_filtered_data.py
├── content_based_filtering.py
├── collaborative_filtering.py
├── hybrid_recommendations.py
├── test_app.py              # Automated tests
├── dockerfile                # Container definition
├── dvc.yaml / dvc.lock       # Reproducible pipeline DAG
└── requirements.txt
```

---

## 📈 Impact / Why This Matters

- **Personalization → engagement:** hybrid approach directly targets the two business metrics that matter most to streaming platforms — *user engagement* and *user retention*.
- **Production-ready, not notebook-only:** the project doesn't stop at a Jupyter notebook — it's versioned (DVC), containerized (Docker), tested and automated (GitHub Actions), and deployed with an industry-standard zero-downtime release strategy (Blue-Green on AWS).
- **Scalability-aware:** Dask was deliberately chosen for the collaborative filtering stage to demonstrate awareness of distributed computing trade-offs at data scale.

---

## 🔮 Future Improvements
- Incorporate deep learning–based embeddings (e.g., Item2Vec/graph-based) for the collaborative filtering stage
- Add a feature store and online feature serving for real-time personalization
- Expand evaluation with A/B testing infrastructure

---

## 📬 Contact

**Saurav** — [GitHub](https://github.com/saurav3k2)

If you found this project interesting, a ⭐ on the repo is appreciated!
