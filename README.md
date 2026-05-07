<div align="center">

# 📡 AI Brand Sentiment Dashboard

### Know exactly how people feel about your brand — across every platform — in real time.

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://reactjs.org)
[![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org)
[![Flask](https://img.shields.io/badge/Flask-3.0-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-336791?style=for-the-badge&logo=postgresql&logoColor=white)](https://postgresql.org)
[![License](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)](LICENSE)

<br/>

[✨ Features](#-features) · [🛠 Tech Stack](#-tech-stack) · [⚡ Quick Start](#-quick-start) · [📁 Project Structure](#-project-structure) · [🔌 API Reference](#-api-reference) · [🚀 Deployment](#-deployment) · [🤝 Contact](#-contact)

</div>

---

## 📌 What It Does

**BrandPulse** is a full-stack AI-powered platform that automatically monitors what people are saying about any brand across the internet — and turns that raw data into clear, actionable insights.

It collects live mentions from **Twitter/X, Reddit, News sites, and Review platforms**, analyzes the emotional tone of each mention using **Natural Language Processing (NLP)**, and displays everything on a beautiful real-time dashboard.

> Perfect for **marketing teams, PR managers, startup founders, and agencies** who want to stop guessing and start knowing what their audience actually thinks.

```
📥 Collect Mentions  →  🧠 Analyze Sentiment  →  📊 Dashboard Insights  →  🔔 Smart Alerts
   (Twitter, Reddit,        (VADER + RoBERTa           (Charts, Health         (Email / Spike
    News, Reviews)           NLP Models)                 Score, Keywords)        Detection)
```

---

## ✨ Features

### 🎯 Core Capabilities

| Feature | Description |
|---|---|
| **Brand Health Score** | Single 0–100 score showing overall brand perception at a glance |
| **Real-time Sentiment** | Live positive / neutral / negative breakdown updated every 15 minutes |
| **Multi-Platform Monitoring** | Tracks Twitter/X, Reddit, Google News, and Review sites simultaneously |
| **Sentiment Timeline** | Visual chart showing how brand sentiment changes over 7, 30, or 90 days |
| **Keyword Analysis** | Discovers which words people associate with your brand (positive & negative) |
| **Smart Alert System** | Instantly notified when sentiment spikes, health score drops, or a crisis starts |
| **Live Text Analyzer** | Paste any text and get instant sentiment score — great for testing campaigns |
| **Competitor Comparison** | Monitor multiple brands side-by-side on the same dashboard |
| **Report Generation** | Export PDF/CSV reports for clients or internal stakeholders |

### 🧠 AI / NLP Pipeline

- **VADER** (Valence Aware Dictionary and sEntiment Reasoner) — fast, rule-based sentiment scoring for social media text
- **RoBERTa** (HuggingFace Transformers) — deep learning model for high-accuracy sentiment on complex sentences
- **Dual-model approach** — VADER runs first for speed; RoBERTa is triggered for low-confidence results
- **Batch processing** — analyzes up to 100 mentions per API call for efficiency

### 📡 Live Updates

- **WebSocket connection** — dashboard updates in real time without page refresh
- **15-minute scrape cycle** — fresh data collected automatically on a schedule
- **Redis queue** — handles high-volume data collection without overloading the server

---

## 🛠 Tech Stack

### Frontend
| Technology | Purpose |
|---|---|
| **React 18** | UI framework with hooks and functional components |
| **Recharts** | Sentiment timeline, donut chart, bar chart visualizations |
| **React Router** | Multi-page navigation (Dashboard, Alerts, Reports, Settings) |
| **Axios** | HTTP client for API communication |
| **Vite** | Ultra-fast development build tool |

### Backend
| Technology | Purpose |
|---|---|
| **Node.js + Express** | REST API server — handles all frontend requests |
| **WebSocket (ws)** | Real-time push updates to connected clients |
| **JWT + bcrypt** | Secure user authentication and session management |
| **Bull + Redis** | Job queue for scheduled scraping tasks |
| **Helmet + Rate Limiter** | API security middleware |

### AI / ML Microservice
| Technology | Purpose |
|---|---|
| **Python + Flask** | Lightweight ML microservice exposing `/analyze` endpoint |
| **VADER Sentiment** | Fast rule-based NLP for social media text |
| **HuggingFace Transformers** | RoBERTa model for deep-learning sentiment analysis |
| **Tweepy** | Official Twitter/X API v2 client |
| **PRAW** | Reddit API wrapper for post and comment collection |
| **NewsAPI** | News article fetching from 80,000+ sources |

### Database & Infrastructure
| Technology | Purpose |
|---|---|
| **PostgreSQL** | Primary database — stores mentions, brands, snapshots, alerts |
| **Redis** | Caching layer + job queue backend |
| **Gunicorn** | Production WSGI server for the Python ML service |
| **Nodemon** | Auto-restart for Node.js during development |

---

---

## 📁 Project Structure

```
Ai-Brand-Sentiment-Dashboard/
│
├── 📄 README.md
├── 📄 .env.example                    ← copy to .env and add your API keys
├── 📄 requirements.txt                ← Python dependencies
│
├── 🗄️ config/
│   └── schema.sql                     ← Full PostgreSQL database schema
│
├── ⚙️ backend/                        ← Node.js REST API
│   ├── package.json
│   └── src/
│       ├── index.js                   ← Express server + WebSocket setup
│       ├── routes/
│       │   ├── auth.js                ← Login, register, JWT
│       │   ├── sentiment.js           ← Sentiment data endpoints
│       │   ├── brands.js              ← Brand CRUD operations
│       │   ├── alerts.js              ← Alert management
│       │   └── reports.js             ← Report generation
│       ├── controllers/
│       │   └── sentimentController.js
│       ├── services/
│       │   └── sentimentService.js    ← Business logic + DB queries
│       └── middleware/
│           └── auth.js                ← JWT authentication guard
│
├── 🎨 frontend/                       ← React 18 + Vite dashboard
│   ├── package.json
│   ├── index.html
│   ├── vite.config.js
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       ├── SentimentDashboard.jsx     ← Main dashboard component
│       ├── services/
│       │   └── api.js                 ← Axios API client
│       └── hooks/
│           └── useSentiment.js        ← Data fetching hook
│
└── 🧠 ml/                            ← Python AI microservice
    ├── sentiment_service.py           ← Flask API: /analyze, /analyze/batch
    └── scraper.py                     ← Twitter, Reddit, News data collector
```

---

## ⚡ Quick Start

### Prerequisites

Make sure you have these installed:

- [Node.js 18+](https://nodejs.org) — for the backend API and frontend
- [Python 3.10+](https://python.org) — for the AI/ML microservice
- [PostgreSQL](https://postgresql.org) — primary database
- [Redis](https://redis.io) — caching and job queue

### 1. Clone the Repository

```bash
git clone https://github.com/pkhaliada-rgb/Ai-Brand-Sentiment-Dashboard.git
cd Ai-Brand-Sentiment-Dashboard
```

### 2. Set Up Environment Variables

```bash
cp .env.example .env
```

Open `.env` and fill in your values:

```env
# Database
DATABASE_URL=postgresql://postgres:yourpassword@localhost:5432/brandpulsedb

# Security
JWT_SECRET=your-long-random-secret-key-here

# API Keys (get free keys from each platform)
TWITTER_BEARER_TOKEN=your_twitter_bearer_token
REDDIT_CLIENT_ID=your_reddit_client_id
REDDIT_CLIENT_SECRET=your_reddit_client_secret
NEWS_API_KEY=your_newsapi_org_key
```

### 3. Set Up the Database

```bash
# Create the database
psql -U postgres -c "CREATE DATABASE brandpulsedb;"

# Run the schema
psql -U postgres -d brandpulsedb -f config/schema.sql
```

### 4. Start the Backend API

```bash
cd backend
npm install
npm run dev
# ✅ Running at http://localhost:4000
```

### 5. Start the Frontend

```bash
cd frontend
npm install
npm run dev
# ✅ Running at http://localhost:5173
```

### 6. Start the ML Microservice

```bash
pip install vaderSentiment flask
python ml/sentiment_service.py
# ✅ Running at http://localhost:5001
```

### 7. Open the Dashboard

Go to **[http://localhost:5173](http://localhost:5173)** in your browser. 🎉

> **Note:** The app works with mock data out of the box — no API keys needed to see the dashboard running. API keys are only needed for collecting real live data.

---

## 🔌 API Reference

### Authentication
```
POST   /api/auth/login          → Get JWT token
POST   /api/auth/register       → Create account
GET    /api/auth/me             → Get current user
```

### Brands
```
GET    /api/brands              → List all monitored brands
POST   /api/brands              → Add a new brand to monitor
PUT    /api/brands/:id          → Update brand settings
DELETE /api/brands/:id          → Remove brand
```

### Sentiment
```
GET    /api/sentiment/:id/overview    → Health score + breakdown (7d/30d/90d)
GET    /api/sentiment/:id/timeline    → Time-series data for charts
GET    /api/sentiment/:id/breakdown   → Per-platform sentiment split
GET    /api/sentiment/:id/keywords    → Top positive/negative keywords
POST   /api/sentiment/analyze         → Analyze any custom text
```

### Alerts & Reports
```
GET    /api/alerts              → List active alerts
POST   /api/alerts              → Create alert rule
PATCH  /api/alerts/:id/read     → Mark alert as read
POST   /api/reports/generate    → Queue a PDF/CSV report
GET    /api/reports/:id         → Check report status + download
```

### ML Microservice
```
POST   /analyze                 → Single text sentiment analysis
POST   /analyze/batch           → Up to 100 texts at once
GET    /health                  → Service status check
```

**Example Request:**
```bash
curl -X POST http://localhost:5001/analyze \
  -H "Content-Type: application/json" \
  -d '{"text": "This product is absolutely amazing, best purchase ever!"}'
```

**Example Response:**
```json
{
  "sentiment": "positive",
  "confidence": 0.9241,
  "scores": {
    "positive": 0.847,
    "neutral": 0.132,
    "negative": 0.021,
    "compound": 0.8316
  },
  "model": "vader"
}
```

---

## 🗄️ Database Schema

The PostgreSQL schema includes 6 main tables:

| Table | Description |
|---|---|
| `users` | Authenticated users with roles (admin, viewer) |
| `brands` | Brands being monitored with keywords and platform config |
| `mentions` | Raw collected mentions with sentiment scores |
| `sentiment_snapshots` | Daily aggregated data for fast dashboard queries |
| `alert_rules` | Configurable alert triggers (threshold, spike, keyword) |
| `keywords` | Extracted keywords with sentiment and frequency counts |

---

## 🚀 Deployment

### Option A — Manual (VPS / Cloud VM)

```bash
# Backend — use PM2 for process management
npm install -g pm2
cd backend && pm2 start src/index.js --name "brandpulse-api"

# Frontend — build static files
cd frontend && npm run build
# Serve with Nginx pointing to /frontend/dist

# ML Service — use Gunicorn
cd ml && gunicorn -w 2 -b 0.0.0.0:5001 sentiment_service:app
```

### Option B — Docker Compose *(coming soon)*

```bash
docker-compose up --build
```

### Environment Setup Checklist for Production

- [ ] Set `NODE_ENV=production` in `.env`
- [ ] Use a strong `JWT_SECRET` (32+ random characters)
- [ ] Set `USE_TRANSFORMER=true` if GPU is available for higher ML accuracy
- [ ] Configure Nginx reverse proxy for frontend + API
- [ ] Enable SSL with Let's Encrypt
- [ ] Set up PostgreSQL backups

---

## ⚙️ Configuration Options

| Variable | Default | Description |
|---|---|---|
| `PORT` | `4000` | Backend API port |
| `ML_PORT` | `5001` | Python ML service port |
| `USE_TRANSFORMER` | `false` | Use RoBERTa (needs GPU) instead of VADER |
| `SCRAPE_INTERVAL_MINUTES` | `15` | How often to collect new mentions |
| `NODE_ENV` | `development` | `production` enables extra security headers |

---

## 🛣️ Roadmap

- [x] Multi-platform data collection (Twitter, Reddit, News, Reviews)
- [x] Dual NLP pipeline (VADER + RoBERTa)
- [x] Real-time WebSocket dashboard updates
- [x] Brand Health Score algorithm
- [x] Smart alert system with severity levels
- [x] Live text sentiment analyzer
- [ ] Docker Compose setup for one-command deployment
- [ ] Email / Slack alert notifications
- [ ] Competitor side-by-side comparison chart
- [ ] Mobile-responsive dashboard
- [ ] GPT-4 powered weekly brand summary report
- [ ] Chrome extension for on-page sentiment highlighting

---

## 🤝 Contact

**Ahmad** — AI/ML Engineer & Full Stack Developer

> Open to freelance projects, collaborations, and full-time opportunities in AI/ML.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/YOUR_LINKEDIN)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/pkhaliada-rgb)
[![Email](https://img.shields.io/badge/Email-Hire_Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:your@email.com)

---

## 📄 License

This project is licensed under the **MIT License** — free to use, modify, and distribute.

See [LICENSE](LICENSE) for full details.

---

<div align="center">

**⭐ If this project helped you or impressed you, please give it a star — it means a lot!**

pkhaliada 
</div>
