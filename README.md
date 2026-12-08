# ⚡ EV Pal – Integrated EV Decision-Support & Ownership Platform

**Making Electric Vehicle Adoption Smarter, Simpler, and More Reliable in India.**

EV Pal is an integrated Electric Vehicle (EV) decision-support and ownership platform designed for the Indian EV market. It helps prospective buyers make informed purchasing decisions and enables existing EV owners to manage their vehicles through data-driven tools, AI-powered assistance, and intelligent recommendations.

The platform combines deterministic calculations, Machine Learning, Retrieval-Augmented Generation (RAG), and Agentic AI to provide reliable and explainable EV-related information.

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [Key Features](#-key-features)
- [Technology Stack](#-technology-stack)
- [System Architecture](#-system-architecture)
- [AI and Machine Learning](#-ai-and-machine-learning)
- [Data Sources](#-data-sources)
- [Project Structure](#-project-structure)
- [Installation and Setup](#-installation-and-setup)
- [Testing](#-testing)
- [Security](#-security)
- [Future Scope](#-future-scope)
- [Core Design Principle](#-core-design-principle)

---

## 🚗 Overview

EV Pal provides two major experiences:

### 1. Buyer Mode

Helps users evaluate and compare electric vehicles before purchasing.

- Explore Indian EV models and specifications.
- Calculate Total Cost of Ownership (TCO).
- Compare EV ownership costs with petrol and diesel vehicles.
- Estimate real-world driving range.
- Check EV subsidy and policy eligibility.
- Discover nearby charging stations.
- Get personalized EV recommendations.

### 2. Owner Mode

Helps existing EV owners manage their vehicles.

- Maintain a personal EV garage.
- Track battery State of Health (SOH).
- Record vehicle maintenance history.
- Log vehicle issues with image attachments.
- Generate issue reports.
- Draft and dispatch service requests.
- Import supported battery/OBD data.

---

## ❗ Problem Statement

Electric vehicle buyers and owners in India face several challenges:

- Difficulty comparing EVs using realistic ownership costs.
- Differences between advertised and real-world driving range.
- Complex central and state EV subsidy policies.
- Limited awareness of charging infrastructure.
- Lack of accessible battery health monitoring.
- Fragmented vehicle maintenance and service information.

EV Pal addresses these challenges through a unified platform that combines calculations, structured data, machine learning, and AI-assisted information retrieval.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| EV Catalog | Browse Indian electric two-wheelers and four-wheelers |
| TCO Calculator | Estimate ownership costs, EMI, savings, and break-even |
| Range Estimator | Estimate practical driving range using vehicle and usage factors |
| Battery SOH | Predict battery State of Health using Machine Learning |
| EV Recommendations | Rank vehicles using Multi-Criteria Decision Making |
| Policy Assistant | Retrieve and explain relevant EV policy information |
| Subsidy Eligibility | Evaluate central and state policy eligibility |
| Charging Stations | Discover nearby charging infrastructure |
| Owner Garage | Manage personal EV records and maintenance |
| Issue Management | Record issues, attach images, and export reports |
| AI Agent | Assist users through bounded tool-calling workflows |
| Vehicle Comparison | Compare multiple EV models |
| Trip Planning | Plan routes with charging stops |

---

## 🛠 Technology Stack

### Frontend

- React 19
- React DOM
- Vite
- JavaScript
- Leaflet
- Google Maps JavaScript API (when configured)

### Backend

- Python 3.12–3.14
- FastAPI
- Uvicorn
- Pydantic
- SQLAlchemy
- Alembic

### Database

- SQLite for local development
- PostgreSQL 16 for production and multi-user deployment

### AI and Machine Learning

- Scikit-learn
- NumPy
- Pandas
- Joblib
- Google Gemini API
- TF-IDF
- Reciprocal Rank Fusion (RRF)
- Retrieval-Augmented Generation (RAG)
- Gemini function calling

### Testing and Code Quality

- Pytest
- Oxlint
- Vite production build

---

## 🏗 System Architecture

EV Pal follows a layered architecture.

```text
                 USER
                   |
                   v
          REACT FRONTEND
             (Vite)
                   |
                   v
            FASTAPI BACKEND
                   |
          +--------+--------+
          |        |        |
          v        v        v
       ROUTERS  SERVICES  SECURITY
          |        |
          |        +----------------+
          |        |        |       |
          v        v        v       v
       DATABASE  ML/AI   RAG     EXTERNAL APIs
          |        |        |       |
          v        v        v       v
       SQLite/  Scikit-  Gemini  Maps/Charging
       Postgres Learn             Services
```

### Architectural Components

- **Frontend Layer:** User interface and interaction.
- **API Layer:** FastAPI endpoints and request validation.
- **Service Layer:** Business logic and calculations.
- **Data Layer:** Database models, repositories, and persistence.
- **AI/ML Layer:** Predictions, recommendations, retrieval, and AI assistance.
- **External Integration Layer:** Maps, charging data, and AI services.

---

## 🧠 AI and Machine Learning

EV Pal uses multiple intelligent techniques for different tasks.

### 1. Battery State of Health Prediction

A Random Forest Regressor estimates battery SOH.

**Input features:**
- Battery age in months.
- Vehicle mileage.
- Fast-charging percentage.
- Climate zone.

**Model pipeline:**
- Feature preprocessing using ColumnTransformer.
- Random Forest regression.
- Model persistence using Joblib.

The training dataset contains 2,000 synthetic records.

### 2. Retrieval-Augmented Generation (RAG)

The Policy Assistant retrieves relevant information from stored EV policy documents before generating an answer.

Retrieval combines:

- TF-IDF keyword retrieval.
- Dense semantic retrieval using embeddings when configured.
- Reciprocal Rank Fusion (RRF) to combine rankings.
- Optional LLM reranking.

Gemini generates responses using the retrieved policy passages.

### 3. Agentic AI

The AI agent uses Gemini function calling to interact with predefined application tools.

Capabilities include:

- Buyer assistance.
- Vehicle and battery diagnostics.
- Policy and charging assistance.
- Service-request drafting.
- Image-based issue diagnosis.
- Human confirmation before dispatching service requests.

The agent uses a bounded execution loop with a maximum of five steps.

### 4. EV Recommendation Engine

The recommendation engine uses Multi-Criteria Decision Making (MCDM).

It applies:

- Min-max normalization.
- Benefit and cost criteria.
- Weighted-sum scoring.
- Ranking of suitable EV models.

### 5. Range Estimation

A deterministic eight-factor physics-proxy approach estimates practical EV range based on vehicle and usage conditions.

---

## 📊 Data Sources

| Dataset | Description |
|---|---|
| `official_vehicles_india.json` | Verified Indian EV catalog containing 68 official vehicle records |
| Policy Markdown documents | EV policy and subsidy information |
| SOH training dataset | 2,000 synthetic battery health records |
| `soh_model.joblib` | Trained battery SOH model |
| `chargers_india.json` | Illustrative fallback charging-station dataset |

The vehicle catalog also includes one retained demo seed record, making 69 active catalog models in total.

---

## 📁 Project Structure

```text
EV-Pal/
│
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── config.py
│   │   ├── security.py
│   │   ├── auth_deps.py
│   │   │
│   │   ├── db/
│   │   │   ├── models.py
│   │   │   ├── database.py
│   │   │   ├── repositories.py
│   │   │   └── seed.py
│   │   │
│   │   ├── routers/
│   │   ├── services/
│   │   └── schemas/
│   │
│   ├── ml/
│   │   ├── train_soh_model.py
│   │   └── soh_model.joblib
│   │
│   ├── tests/
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   ├── components/
│   │   └── api/
│   │       └── client.js
│   │
│   ├── package.json
│   └── vite.config.js
│
├── data/
│   ├── official_vehicles_india.json
│   └── chargers_india.json
│
├── docs/
│   └── policies/
│
├── .gitignore
└── README.md
```

*The structure above is a logical overview; actual filenames and locations should match the repository.*

---

## ⚙️ Installation and Setup

### Prerequisites

Install the following:

- Python 3.12 or later.
- Node.js and npm.
- Git.
- Google Gemini API key for AI-powered features.

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd EV-Pal
```

### 2. Backend Setup

```bash
cd backend

python -m venv venv
```

Activate the virtual environment.

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure the environment variables required by the application, including the Gemini API key and authentication settings. Refer to the backend configuration for the exact variable names.

Start the backend:

```bash
uvicorn app.main:app --reload
```

Backend API:

```text
http://127.0.0.1:8000
```

API documentation:

```text
http://127.0.0.1:8000/docs
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL displayed by Vite in your terminal.

### 4. Production Build

```bash
npm run build
```

---

## 🧪 Testing

EV Pal includes automated backend tests and frontend code-quality checks.

Run backend tests:

```bash
cd backend
pytest
```

Run frontend linting:

```bash
cd frontend
npx oxlint .
```

Create the production frontend build:

```bash
npm run build
```

### Verified Project Results

| Verification | Result |
|---|---:|
| Backend tests | 92 passed |
| Failed backend tests | 0 |
| Test files | 14 |
| Frontend lint warnings | 0 |
| Frontend lint errors | 0 |
| Production build | Passed |

These results reflect the documented project verification status.

---

## 🔐 Security

Security is an important part of EV Pal.

Implemented security mechanisms include:

- Password hashing using `hashlib.scrypt`.
- JWT-based authentication.
- Short-lived access tokens.
- HttpOnly refresh-token cookies.
- Refresh-token rotation and reuse detection.
- Account lockout after repeated failed login attempts.
- API rate limiting.
- User-scoped authorization to prevent IDOR.
- File upload validation and size restrictions.
- Webhook SSRF protection.
- CORS allowlisting.
- OWASP security headers.
- Audit and security event logging.

---

## 🚀 Future Scope

Potential future improvements include:

- Live integration with vehicle BMS and OBD-II systems.
- More accurate battery degradation models using real-world datasets.
- Expanded EV charging network integrations.
- Real-time charger availability and tariff information.
- More Indian state EV policy coverage.
- Improved trip planning and charging recommendations.
- Mobile application development.
- Advanced predictive maintenance.
- Integration with EV manufacturers and service providers.

---

## 🌱 Sustainable Development Goals

EV Pal supports the following UN Sustainable Development Goals:

| SDG | Contribution |
|---|---|
| SDG 7 – Affordable and Clean Energy | Supports informed adoption of electric mobility |
| SDG 9 – Industry, Innovation and Infrastructure | Uses AI and digital infrastructure for EV services |
| SDG 11 – Sustainable Cities and Communities | Encourages cleaner urban transportation |
| SDG 12 – Responsible Consumption and Production | Helps users make informed vehicle ownership decisions |
| SDG 13 – Climate Action | Supports the transition toward lower-emission mobility |

---

## 💡 Core Design Principle

### "Computed, Not Hallucinated."

EV Pal follows a strict separation between numerical computation and AI-generated explanations.

- Vehicle prices, subsidies, TCO, EMI, break-even, range, battery SOH, and recommendations are generated by deterministic formulas, structured data, or trained ML models.
- Gemini is used for contextual explanations, retrieved-policy Q&A, and bounded tool-assisted workflows.
- AI-generated text is not treated as the source of truth for numerical calculations.

This approach improves reliability, transparency, and user trust.

---

## 👨‍💻 Project Information

**Project:** EV Pal – Integrated EV Decision-Support & Ownership Platform

**Domain:** Electric Mobility | Artificial Intelligence | Machine Learning | Web Development

**Primary Market:** India

**Backend:** Python and FastAPI

**Frontend:** React and Vite

**Database:** SQLite / PostgreSQL

**AI:** Google Gemini

**Machine Learning:** Scikit-learn

---

⭐ If you find this project interesting, consider giving the repository a star!

**EV Pal – Making EV Ownership Smarter.**
