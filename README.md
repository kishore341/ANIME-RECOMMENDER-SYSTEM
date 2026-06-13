# 🎌 Anime Recommender System — End-to-End LLMOps Project

> A production-grade, RAG-based Anime Recommendation System built using LangChain, ChromaDB, Groq LLM, and Streamlit — fully containerized and deployed on GCP with Kubernetes orchestration and Grafana Cloud monitoring.

---

## 📸 Demo

![Anime Recommender Demo](output_screenshot.png)

> **Example query:** *"I want similar anime to Bleach"*
> The system returns 3 contextually relevant recommendations with plot summaries and reasoning — powered by RAG + LLM.

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Pipeline Details](#-pipeline-details)
- [Deployment — LLMOps](#-deployment--llmops)
- [Monitoring](#-monitoring)
- [Environment Variables](#-environment-variables)
- [Future Improvements](#-future-improvements)

---

## 🧠 Overview

This project demonstrates a complete **LLMOps lifecycle** — from raw data ingestion to a live, monitored AI application running on the cloud.

The system accepts natural language anime preferences from a user (e.g., *"light-hearted anime with school settings"* or *"similar to Bleach"*) and returns **3 tailored anime recommendations**, each with:

- A concise plot summary
- A clear explanation of why it matches the user's preferences

Built on top of a **Retrieval-Augmented Generation (RAG)** pipeline using the MyAnimeList (MAL) dataset, this project goes beyond a simple prototype — it is **Dockerized**, **Kubernetes-deployed**, and **Grafana-monitored** like a real production system.

---

## 🏗️ Architecture

```
User Query (Streamlit UI)
        │
        ▼
AnimeRecommendationPipeline
        │
        ├── VectorStoreBuilder (ChromaDB)
        │       ├── CSVLoader → CharacterTextSplitter
        │       └── HuggingFace Embeddings (all-MiniLM-L6-v2)
        │
        └── AnimeRecommender
                ├── Groq LLM (llama-3.1-8b-instant)
                ├── RetrievalQA Chain (LangChain)
                └── Custom Prompt Template
                        └── Returns 3 recommendations
                            with plot summary + reasoning
```

**Data Flow:**

```
Raw CSV (MAL Dataset)
    └── AnimeDataLoader → combined_info field
            └── Processed CSV
                    └── ChromaDB Vector Store (persisted)
                            └── Retriever → RetrievalQA → LLM → Response
```

---

## 🛠️ Tech Stack

| Category | Technology |
|---|---|
| **Language** | Python 3.10 |
| **LLM Framework** | LangChain |
| **LLM Provider** | Groq (`llama-3.1-8b-instant`) |
| **Embeddings** | HuggingFace (`all-MiniLM-L6-v2`) |
| **Vector Store** | ChromaDB |
| **Frontend** | Streamlit |
| **Data Processing** | Pandas |
| **Containerization** | Docker |
| **Orchestration** | Kubernetes (Minikube) |
| **Cloud Platform** | Google Cloud Platform (GCP) |
| **Monitoring** | Grafana Cloud (via Helm) |
| **Dataset** | MyAnimeList (MAL) — synopsis + genres |

---

## 📁 Project Structure

```
ANIME-RECOMMENDER/
│
├── app/
│   ├── __init__.py
│   └── app.py                  # Streamlit frontend
│
├── config/
│   ├── __init__.py
│   └── config.py               # API keys and model config
│
├── data/
│   ├── anime_with_synopsis.csv # Raw MAL dataset
│   └── anime_updated.csv       # Processed output (generated)
│
├── pipeline/
│   ├── __init__.py
│   ├── build_pipeline.py       # One-time: builds vector store
│   └── pipeline.py             # AnimeRecommendationPipeline class
│
├── src/
│   ├── __init__.py
│   ├── data_loader.py          # AnimeDataLoader — data preprocessing
│   ├── vector_store.py         # VectorStoreBuilder — ChromaDB ops
│   ├── recommender.py          # AnimeRecommender — RetrievalQA chain
│   └── prompt_template.py      # Custom LangChain prompt template
│
├── utils/
│   ├── __init__.py
│   ├── logger.py               # Custom logging utility
│   └── custom_exception.py     # Custom exception with traceback info
│
├── chroma_db/                  # Persisted ChromaDB vector store (generated)
├── logs/                       # Application logs (generated)
│
├── Dockerfile
├── llmops-k8s.yaml             # Kubernetes Deployment + Service manifest
├── requirements.txt
├── setup.py
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10+
- Docker (for containerized run)
- Groq API Key — [Get here](https://console.groq.com/)
- HuggingFace API Token — [Get here](https://huggingface.co/settings/tokens)

---

### 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/anime-recommender.git
cd anime-recommender
```

### 2. Set Up Virtual Environment

```bash
python -m venv venv
source venv/bin/activate        # Linux/Mac
venv\Scripts\activate           # Windows
```

### 3. Install Dependencies

```bash
pip install -e .
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory:

```env
GROQ_API_KEY=your_groq_api_key_here
HUGGINGFACEHUB_API_TOKEN=your_huggingface_token_here
```

### 5. Build the Vector Store (One-time Step)

This processes the raw CSV and builds the ChromaDB vector store:

```bash
python pipeline/build_pipeline.py
```

Expected output:
```
INFO - Starting to build pipeline...
INFO - Data loaded and processed...
INFO - Vector store Built successfully...
INFO - Pipeline built successfully...
```

### 6. Run the Streamlit App

```bash
streamlit run app/app.py
```

Navigate to `http://localhost:8501` and start querying!

---

### 🐳 Run with Docker

```bash
# Build image
docker build -t llmops-app:latest .

# Run container
docker run -p 8501:8501 \
  -e GROQ_API_KEY=your_key \
  -e HUGGINGFACEHUB_API_TOKEN=your_token \
  llmops-app:latest
```

---

## 🔧 Pipeline Details

### Data Loader (`src/data_loader.py`)

- Reads the raw MAL CSV with columns: `Name`, `Genres`, `sypnopsis`
- Creates a `combined_info` field:
  ```
  Title: <name> Overview: <synopsis> Genres: <genres>
  ```
- Saves the processed single-column CSV for vector ingestion

### Vector Store (`src/vector_store.py`)

- Uses `CSVLoader` to load the processed CSV
- Splits documents with `CharacterTextSplitter` (chunk_size=1000, overlap=0)
- Generates embeddings using `HuggingFaceEmbeddings` (`all-MiniLM-L6-v2`)
- Persists the vector store to `chroma_db/` directory using ChromaDB

### Recommender (`src/recommender.py`)

- Initializes `ChatGroq` with `llama-3.1-8b-instant` at temperature=0
- Builds a `RetrievalQA` chain with `chain_type="stuff"`
- Uses a custom prompt template that instructs the LLM to return exactly **3 recommendations** with plot summary + reasoning

### Custom Prompt Template (`src/prompt_template.py`)

```
You are an expert anime recommender...
For each question, suggest exactly three anime titles. For each recommendation, include:
1. The anime title
2. A concise plot summary (2-3 sentences)
3. A clear explanation of why this anime matches the user's preferences
```

### Streamlit App (`app/app.py`)

- Single-page UI with a text input for user preferences
- Uses `@st.cache_resource` to initialize the pipeline only once per session
- Displays recommendations using `st.markdown` for clean formatting

---

## ☁️ Deployment — LLMOps

This project is deployed on **Google Cloud Platform** using a full Kubernetes-based LLMOps setup.

### Infrastructure

| Component | Details |
|---|---|
| **Cloud Provider** | Google Cloud Platform |
| **VM** | Ubuntu 24.04 LTS, E2 Standard |
| **RAM** | 16 GB |
| **Disk** | 256 GB |
| **Container Runtime** | Docker |
| **Orchestrator** | Kubernetes (Minikube) |

### Kubernetes Manifest (`llmops-k8s.yaml`)

```yaml
# Deployment: 1 replica, pulls local image
# Service: LoadBalancer on port 80 → container port 8501
# Secrets: GROQ_API_KEY and HUGGINGFACEHUB_API_TOKEN via K8s Secrets
```

### Deployment Steps

```bash
# 1. Point Docker daemon to Minikube's registry
eval $(minikube docker-env)

# 2. Build image inside Minikube's Docker context
docker build -t llmops-app:latest .

# 3. Create Kubernetes secrets for API keys
kubectl create secret generic llmops-secrets \
  --from-literal=GROQ_API_KEY="your_key" \
  --from-literal=HUGGINGFACEHUB_API_TOKEN="your_token"

# 4. Deploy to Kubernetes
kubectl apply -f llmops-k8s.yaml

# 5. Verify pods are running
kubectl get pods

# 6. Start Minikube tunnel (in a separate terminal)
minikube tunnel

# 7. Forward service port
kubectl port-forward svc/llmops-service 8501:80 --address 0.0.0.0
```

App accessible at: `http://<VM_EXTERNAL_IP>:8501`

---

## 📊 Monitoring

Grafana Cloud is integrated for full Kubernetes cluster observability.

```bash
# Create monitoring namespace
kubectl create ns monitoring

# Add Grafana Helm repo
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

# Deploy Grafana K8s monitoring stack
helm upgrade --install --atomic --timeout 300s grafana-k8s-monitoring \
  grafana/k8s-monitoring \
  --namespace "monitoring" \
  --values values.yaml

# Verify monitoring pods
kubectl get pods -n monitoring
```

**Metrics tracked:** Pod health, CPU/memory usage, container restarts, cluster node status.

---

## 🔑 Environment Variables

| Variable | Description | Required |
|---|---|---|
| `GROQ_API_KEY` | API key for Groq LLM access | ✅ Yes |
| `HUGGINGFACEHUB_API_TOKEN` | Token for HuggingFace embeddings | ✅ Yes |

> ⚠️ Never commit your `.env` file. It is listed in `.gitignore`.

---

## 🔮 Future Improvements

- [ ] Add support for multi-turn conversational recommendations
- [ ] Integrate a reranker model for improved retrieval quality
- [ ] Add user session history for personalized recommendations
- [ ] Expand dataset with more recent anime (post-2020)
- [ ] CI/CD pipeline with GitHub Actions for automated Docker builds
- [ ] Replace Minikube with a managed GKE cluster for production scaling
- [ ] Add evaluation metrics (faithfulness, relevance) using RAGAs framework
