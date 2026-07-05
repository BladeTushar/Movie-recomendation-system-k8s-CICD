![Movie Recommender CI Pipeline](https://github.com/your-username/your-repo/actions/workflows/ci.yaml/badge.svg)

# Movie Recommendation System

An end-to-end content-based movie recommendation engine — from data scraping to a Streamlit frontend — now fully containerized with **Docker**, deployed on **Kubernetes** via a local **Kind** cluster, packaged with a custom **Helm** chart, and validated on every push with a **GitHub Actions** CI pipeline.

Original write-up: [End-to-End Movie Recommendation System (Medium)](https://medium.com/geekculture/end-to-end-movie-recommendation-system-49b29a8b57ac)

---

## STEP 1: Data Scraping

Data was scraped from the IMDB website (using BeautifulSoup). Refer to `Web Scraping_new.py` in this repository.

This dataset consists of the top 1000 movies based on popularity, and the range (count) of movies can be modified in the above-mentioned Python script based on preference.

## STEP 2: Creating a Content-Based Recommendation System

Refer to `Content based recommendation.py`.

Content-based filtering uses item features to recommend other items similar to what the user likes, based on their previous actions or explicit feedback.

![image](https://user-images.githubusercontent.com/64595758/130803753-2211bcc9-a9f2-4bf8-952f-b9f044130f33.png)

## STEP 3: Creating a Frontend for Model Serving

The frontend is built with **Streamlit**. It takes input from the user and returns the top 5 similar movies, using the recommendation system built in Step 2.

## STEP 4: Model Deployment

The application is now deployed through a complete MLOps pipeline:

- **Docker** — the app is containerized using a multi-stage build for a lightweight production image.
- **Kubernetes (Kind)** — the container is deployed on a local Kind cluster (`tws-cluster`) to manage and scale the application.
- **Helm** — deployment and service configuration are packaged into a reusable Helm chart instead of raw manifests.
- **GitHub Actions** — every push is linted and build-checked automatically before it's considered safe to deploy.

![image](https://user-images.githubusercontent.com/64595758/130807050-ab633c7c-5f54-448a-9fc7-aa680756736d.png)

This application's frontend is dynamic and changes based on the system theme. To match the appearance in the image above, go to Settings in the top-right corner of the app and switch the theme to dark.

---

## 🧱 Tech Stack

| Layer | Tool |
|---|---|
| Data Collection | BeautifulSoup (web scraping) |
| ML / Recommendation | Pandas, Scikit-learn (content-based filtering) |
| App | Python, Streamlit |
| Containerization | Docker (multi-stage build) |
| Orchestration | Kubernetes (Kind — Kubernetes IN Docker) |
| Packaging | Helm |
| CI/CD | GitHub Actions |

---

## 📁 Project Structure

```
.
├── Web Scraping_new.py             # IMDB data scraping script
├── Content based recommendation.py # Recommendation model
├── app.py                          # Streamlit application entry point
├── requirements.txt                # Python dependencies
├── Dockerfile                      # Multi-stage optimized build
├── movie-recommender-chart/        # Helm chart
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│       ├── deployment.yaml
│       └── service.yaml
├── .github/
│   └── workflows/
│       └── ci.yaml                 # GitHub Actions pipeline
├── deploy.sh                       # Local build → load → deploy helper script
└── README.md
```

---

## 🐳 Docker

The image is built using a **multi-stage Dockerfile** to keep the final image lightweight — compiler tooling used to build Python packages is discarded, and only the compiled dependencies plus app code make it into the final runtime layer.

**Dockerfile**
```dockerfile
# ==========================================
# STAGE 1: The Builder (Compiles dependencies)
# ==========================================
FROM python:3.10-slim AS builder

WORKDIR /workspace

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt --user

# ==========================================
# STAGE 2: The Runtime (Lightweight execution layer)
# ==========================================
FROM python:3.10-slim

WORKDIR /workspace

COPY --from=builder /root/.local /root/.local
COPY . .

ENV PATH=/root/.local/bin:$PATH

EXPOSE 8501

CMD ["streamlit", "run", "app.py", "--server.port=8501", "--server.address=0.0.0.0"]
```

### Build the image

```bash
docker build -t movie-recommender:latest .
```

### Run it standalone (without Kubernetes)

```bash
docker run -p 8501:8501 movie-recommender:latest
```

Visit **http://localhost:8501**

---

## ☸️ Kubernetes (via Kind)

The app runs on a local **Kind** cluster named `tws-cluster`. Since Kind nodes don't share your host's Docker image cache, images built locally must be explicitly loaded into the cluster.

### 1. Load the image into the cluster

```bash
kind load docker-image movie-recommender:latest --name tws-cluster
```

### 2. Deploy

Deployment and Service are managed via the **Helm chart** (see below) rather than raw manifests.

### 3. Verify

```bash
kubectl get pods
```

### 4. Access the app

The Service is exposed as `ClusterIP` (internal-only), so traffic is bridged out with port-forwarding:

```bash
kubectl port-forward service/production-movie-service 8501:8501
```

Visit **http://localhost:8501**

---

## ⛵ Helm

Instead of managing raw YAML manifests by hand, the app is packaged as a **Helm chart** (`movie-recommender-chart/`), making configuration (replica count, image tag, resource limits, service type) fully adjustable through a single `values.yaml` control panel.

### Key values (`movie-recommender-chart/values.yaml`)

```yaml
replicaCount: 1

image:
  repository: movie-recommender
  tag: "latest"
  pullPolicy: Never

service:
  type: ClusterIP
  port: 8501

resources:
  limits:
    cpu: 500m
    memory: 512Mi
  requests:
    cpu: 200m
    memory: 256Mi
```

### Install

```bash
helm install production-movie ./movie-recommender-chart
```

### Upgrade (after code/image/config changes)

```bash
helm upgrade production-movie ./movie-recommender-chart
```

### Rollback

```bash
helm history production-movie
helm rollback production-movie <REVISION_NUMBER>
```

### Uninstall

```bash
helm uninstall production-movie
```

---

## 🔁 Local Deploy Script

To avoid re-typing the build → load → upgrade sequence every time, `deploy.sh` automates the full local development loop:

```bash
#!/usr/bin/env bash
set -e

echo "📦 Building optimized container..."
docker build --no-cache -t movie-recommender:latest .

echo "🚚 Injecting image into tws-cluster..."
kind load docker-image movie-recommender:latest --name tws-cluster

echo "♻️ Rolling out update via Helm..."
helm upgrade --install production-movie ./movie-recommender-chart

echo "✅ App synced and running."
```

Run it with:

```bash
chmod +x deploy.sh
./deploy.sh
```

---

## 🚀 CI/CD — GitHub Actions

Every push or pull request to `main` triggers an automated pipeline (`.github/workflows/ci.yaml`) that validates the project before it's considered safe to deploy:

1. **Checkout code**
2. **Lint Python** (`flake8`) — catches syntax errors / undefined names
3. **Lint Helm chart** (`helm lint`) — catches template/indentation errors before they ever reach the cluster
4. **Build the Docker image** (via Buildx) — confirms the multi-stage Dockerfile compiles cleanly

```yaml
name: Movie Recommender CI Pipeline

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

jobs:
  validate-and-build:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout Code
      uses: actions/checkout@v4

    - name: Set up Python 3.10
      uses: actions/setup-python@v5
      with:
        python-version: '3.10'

    - name: Lint Python Code
      run: |
        python -m pip install --upgrade pip
        pip install flake8
        flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics

    - name: Set up Helm
      uses: azure/setup-helm@v4
      with:
        version: 'v3.12.0'

    - name: Lint Helm Chart
      run: |
        helm lint ./movie-recommender-chart

    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v3

    - name: Build Container Image
      uses: docker/build-push-action@v5
      with:
        context: .
        file: ./Dockerfile
        push: false
        tags: movie-recommender:latest
```

> CI here validates the app (lint + build check) on every push. Actual deployment to the local `tws-cluster` is done manually via `./deploy.sh`, since GitHub's cloud runners can't reach a cluster running on your laptop.

---

## 🏁 Full Local Workflow

```
1. Edit app.py / Helm templates
                │
                ▼
2. ./deploy.sh   → build image, load into Kind, helm upgrade
                │
                ▼
3. kubectl port-forward service/production-movie-service 8501:8501
                │
                ▼
4. git push origin main   → GitHub Actions lints & validates the build
```

---

## 🗺️ Roadmap / Possible Next Steps

- **Persistent data layer** — move movie metadata out of baked-in `.pkl` files into Postgres/MongoDB
- **Redis caching** — cache recommendation lookups for faster repeat queries
- **Ingress controller** — replace manual `port-forward` with a stable local hostname (e.g. `movie.local`)
- **Self-hosted GitHub Actions runner** — register a runner on the same machine as `tws-cluster` so CI can fully own the deploy step, not just validation
- **HPA (Horizontal Pod Autoscaler)** — scale replicas automatically under load

---

P.S. — This is a project built out of curiosity, evolving step by step from a simple scraped-data recommendation model into a fully containerized, orchestrated, and CI-validated deployment. There are far more complex and advanced algorithms that could be implemented to make the recommendation engine itself smarter — this project is more about the end-to-end journey from data to a running, scalable service.

I hope this is a stepping stone for more advanced things.

Happy Learning!
