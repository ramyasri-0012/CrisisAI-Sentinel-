CrisisAI Sentinel
Real-Time Social Media Sentiment and Crisis Detection System using NLP and Deep Learning

Python Flask NLP

📌 Project Overview
CrisisAI Sentinel is a real-time crisis detection system that monitors social media and news feeds to identify emerging disaster events using NLP and Machine Learning.

The system processes live text from Twitter, Reddit, RSS news, and USGS earthquake feeds, applies a 6-step ML pipeline, and displays results on an interactive real-time dashboard.
-------------------------------------------------------------------------------------------------------------------------
🏗️ Architecture
Data Sources → NLP Preprocessing → Deep Learning Models → ML Models → Crisis Score → Dashboard
Layer	Technology	Purpose
Data Collection	Reddit API, USGS, RSS, GDELT	Multi-source real-time feeds
Preprocessing	NLTK, BeautifulSoup, emoji, contractions	Text cleaning & normalization
Sentiment Analysis	DistilBERT / VADER	Distress score per post
Embeddings	SentenceTransformers (all-MiniLM-L6-v2)	Semantic vector representations
Clustering	K-Means + DBSCAN	Semantic groups + geographic hotspots
Topic Detection	Zero-Shot Classification (BART-MNLI)	Disaster category labeling
Anomaly Detection	Isolation Forest	Unusual event detection
Crisis Scoring	Weighted Index	Composite threat assessment [0, 1]
Dashboard	Flask + Socket.IO + Plotly	Real-time visualization
-------------------------------------------------------------------------------------------------------------------------
📁 Project Structure
NLP/
├── run.py                    ← Entry point (python run.py)
├── wsgi.py                   ← Production WSGI (Gunicorn)
├── config.py                 ← All configuration settings
├── requirements.txt          ← Dependencies
│
├── app/
│   ├── __init__.py           ← Flask app factory
│   ├── core.py               ← ML pipeline + streaming engine
│   │
│   ├── routes/               ← HTTP + WebSocket handlers
│   │   ├── auth.py           ← Login / logout
│   │   ├── main.py           ← Dashboard page views
│   │   ├── api.py            ← REST API (/api/*)
│   │   └── socket_events.py  ← Real-time Socket.IO events
│   │
│   ├── models/               ← ALL machine learning modules
│   │   ├── sentiment.py      ← DistilBERT + VADER sentiment
│   │   ├── clustering.py     ← K-Means + DBSCAN clustering
│   │   ├── topic_model.py    ← Zero-Shot topic detection
│   │   ├── anomaly.py        ← Isolation Forest
│   │   ├── crisis_scorer.py  ← Weighted Crisis Index
│   │   ├── preprocessing.py  ← Advanced NLP pipeline
│   │   └── preprocessor.py   ← TF-IDF vectorizer
│   │
│   ├── data/                 ← Data sources & vocabulary
│   │   ├── realtime_stream.py ← Multi-source streamer
│   │   ├── stream_simulator.py ← Synthetic data generator
│   │   └── disaster_keywords.py ← Crisis vocabulary
│   │
│   ├── utils/
│   │   ├── alert_system.py   ← Alert management
│   │   └── logger.py         ← Centralized logging
│   │
│   ├── templates/            ← Jinja2 HTML pages
│   └── static/               ← CSS + JavaScript
│
├── scripts/                  ← Standalone utility scripts
└── docs/                     ← Architecture documentation
------------------------------------------------------------------------------------------------------------------------
⚙️ Setup & Installation
1. Clone / extract the project
cd NLPProject/NLP
2. Create virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # Linux/Mac
3. Install dependencies
pip install -r requirements.txt
4. Run the server
python run.py
5. Open dashboard
http://127.0.0.1:5000/login
Username: admin  |  Password: admin
-----------------------------------------------------------------------------------------------------------------------
🔌 API Reference
Method	Endpoint	Description
GET	/api/health	System health check
GET	/api/status	Bootstrap + model status
GET	/api/alerts	Recent crisis alerts
GET	/api/stats	Crisis index statistics
GET	/api/topics	Topic distribution
GET	/api/geo	Geographic distress points
POST	/api/simulate_crisis	Inject test crisis event
GET	/api/cluster_profiles	Per-cluster analysis
------------------------------------------------------------------------------------------------------------------------
🧠 Algorithms Used
1. NLP Preprocessing Pipeline
Contraction expansion (can't → cannot)
HTML tag stripping (BeautifulSoup)
Emoji conversion (🚨 → rotating_light)
URL / mention removal
Tokenization (NLTK TweetTokenizer)
Stopword removal (crisis-aware — preserves urgent, help, not)
Lemmatization (WordNet)
2. Sentiment Analysis
Primary: DistilBERT fine-tuned on SST-2 (HuggingFace Transformers)
Fallback: VADER (rule-based, works without GPU)
Output: distress score [0, 1] + sentiment label
3. Semantic Embeddings
Model: all-MiniLM-L6-v2 (SentenceTransformers)
Output: 384-dimensional semantic vectors
4. Clustering
K-Means: Groups semantically similar posts (k=8)
DBSCAN: Identifies geographic hotspots from (lat, lon)
5. Topic Detection
Zero-Shot Classification via facebook/bart-large-mnli
Labels: earthquake, flood, wildfire, hurricane, pandemic, etc.
6. Anomaly Detection
Isolation Forest: Detects statistically unusual posts
Volume Anomaly: Z-score based spike detection
7. Crisis Index Score
Score = 0.25 × Sentiment  +  0.25 × Anomaly  +  0.20 × Cluster
      + 0.15 × Keywords   +  0.10 × Volume   +  0.05 × Engagement
Severity levels: CRITICAL (≥0.90) → HIGH (≥0.75) → MODERATE (≥0.55) → LOW
-------------------------------------------------------------------------------------------------------------------------
🔮 Future Enhancements
 Twitter/X API v2 integration (real tweets)
 BERT fine-tuned on disaster tweets (CrisisNLP dataset)
 Multi-language support (mBERT)
 Push notification system (email/SMS alerts)
 Docker + Kubernetes deployment
 User authentication with roles (admin, analyst, viewer)
 -----------------------------------------------------------------------------------------------------------------------
👨‍💻 Team
Final Year B.Tech Project — Computer Science & Engineering

Project Title: CrisisAI Sentinel: Real-Time Social Media Sentiment and Crisis Detection System using NLP and Deep Learning
