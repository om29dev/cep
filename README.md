# UIIS — Urban Issues Intelligent System 💧

![Version](https://img.shields.io/badge/version-1.0.0-blue?style=flat-square)
![License](https://img.shields.io/badge/license-ISC-green?style=flat-square)
![React](https://img.shields.io/badge/React-19.2-61DAFB?style=flat-square&logo=react&logoColor=black)
![MUI](https://img.shields.io/badge/MUI-7.3-007FFF?style=flat-square&logo=mui&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express%205-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16+-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![AI](https://img.shields.io/badge/AI-Gemini%202.5%20%2B%20RoBERTa-FF6F00?style=flat-square)
![Blockchain](https://img.shields.io/badge/Blockchain-SHA--256%20PoW%20Ledger-8A2BE2?style=flat-square)

---

## 🔭 Overview

**UIIS (Urban Issues Intelligent System)** is an AI-powered, blockchain-verified municipal water management and civic grievance intelligence platform. Designed for smart city water departments (such as PCMC), UIIS bridges the gap between citizens and municipal officers by combining **local Zero-Shot NLP classification**, **Google Gemini generative AI**, **cryptographic tamper-evident logging**, and **graph-theoretic pipeline network analysis** on an interactive GIS map.

> *"Transforming urban water governance through AI intelligence, graph-based pipeline analytics, and tamper-evident transparency."*

---

## ✨ Key Features

### 🤖 Dual-Engine AI & NLP Pipeline
- **Local Zero-Shot Classification (`Xenova/roberta-large-mnli`)**: Automatically categorizes incoming citizen complaints into 12 water-specific categories (*Water Leakage*, *Water Contamination*, *No Water Supply*, *Low Water Pressure*, *Sewerage/Drainage Blockage*, etc.), assigns urgency levels (*Emergency*, *High*, *Medium*, *Low*), and filters out spam or non-water-related submissions locally.
- **Officer AI Assistant (`Gemini 2.5 Flash`)**: Context-aware operational assistant for municipal officers that analyzes complaint details, suggests technical actions, and drafts citizen-facing resolution replies.
- **AI Formal Letter Generator (`Gemini 2.5 Flash`)**: Enables guest citizens to generate formal, ready-to-send municipal complaint letters and look up the relevant ward officer's email.

### 🗺️ Water Intelligence & Graph Analytics
- **Interactive GIS Pipeline Map (`Leaflet` / `react-leaflet`)**: Visualizes water supply pipelines, reservoirs (ESRs), complaint hotspots, and ward boundaries in real time.
- **Dijkstra's Shortest-Path & Downstream Tracing**: Uses a Min-Heap priority queue over the pipeline graph to trace upstream/downstream impact from any reported node.
- **Max-Flow Min-Cut Analysis (Edmonds-Karp)**: Computes network flow capacities and identifies critical pipeline bottlenecks across the distribution network.
- **Spatial Correlation & Prioritization**: Clusters nearby complaints within a 1.0 km Haversine radius to detect systemic leaks or contamination events and ranks issues by severity and urgency.

### 🔗 Blockchain Transparency Layer (Tamper-Evident Ledger)
- **SHA-256 Hash Chaining**: Every complaint record is cryptographically hashed using Node's `crypto` module (`user_id`, `category`, `location`, `description`, `area`, `ward`, `previous_hash`, `ai_urgency`, and `nonce`) and linked to the preceding record's hash (starting from a 64-zero genesis hash).
- **Proof-of-Work (PoW) Mining & Fork Prevention**: New complaint blocks are mined by iterating a `nonce` until the SHA-256 digest meets the difficulty target (`startsWith('0')`) inside an `EXCLUSIVE MODE` PostgreSQL table lock to prevent concurrent write forks.
- **Anti-Manipulation & Full Chain Audit (`/api/blockchain/verify`)**: Recomputes every block's hash from genesis to tip, verifying `isHashValid`, `isChainValid`, and `isDifficultyMet` so any unauthorized deletion or database tampering is immediately detected.

### 👥 Role-Based Portals & Citizen Experience
- **Citizen Portal**: Email OTP registration, geo-tagged complaint submission with multi-image evidence upload, live status tracking, and in-app notifications.
- **Guest Reporting**: Quick issue reporting and AI-assisted formal complaint letter generation without requiring an account.
- **Officer Portal**: Analytics dashboard (`Recharts`), complaint resolution workflow with photographic proof upload, AI assistant drawer, and Water Intelligence GIS dashboard.
- **Admin Portal**: User and officer account management, role provisioning, and account moderation (block/unblock).
- **Multi-Language Support & Presentation Mode**: Built-in Google Translate widget and a dedicated `/presentation` route for project showcases.

---

## 🖼️ Website Screenshots

| Landing Page & Hero | The UIIS Solution (Workflow) |
| :---: | :---: |
| ![Landing Page](docs/images/hero-landing.jpg) | ![The UIIS Solution](docs/images/how-it-works.png) |
| *Main landing page with role portals and live integrity highlights* | *4-step citizen submission, AI analysis, GIS visualization & action flow* |

| Powerful Features Showcase | Immutable Trust via Blockchain |
| :---: | :---: |
| ![Features Showcase](docs/images/features-showcase.jpg) | ![Blockchain Transparency](docs/images/blockchain-transparency.jpg) |
| *AI analysis, blockchain verification, heatmaps, and real-time alerts* | *SHA-256 cryptographic proof-of-integrity and anti-manipulation layer* |

---

## 🛠️ Technology Stack

### Frontend
| Technology | Purpose |
| :--- | :--- |
| **React 19** + **Vite 7** | Component-based UI with fast SWC bundling and HTTPS dev support (`vite-plugin-mkcert`) |
| **Material UI (MUI v7)** & **Emotion** | Design system, DataGrid, Date Pickers, and responsive theming (Light/Dark mode) |
| **Leaflet** & **React-Leaflet** | Interactive GIS mapping, custom markers, polylines, and spatial overlays |
| **Recharts** | Interactive analytics charts for officer and admin dashboards |
| **Framer Motion** | Smooth page transitions and micro-animations |
| **React Router v7** | Client-side routing with role-protected routes |
| **Axios** | Cookie-authenticated API communication |
| **Lucide React** & **MUI Icons** | Consistent vector iconography |

### Backend & Database
| Technology | Purpose |
| :--- | :--- |
| **Node.js** + **Express 5** | RESTful API server and static evidence file serving |
| **PostgreSQL (`pg`)** | Relational storage for users, complaints, OTPs, notifications, and pipeline topology |
| **JWT** + **Cookie-Parser** + **bcryptjs** | Stateless HTTP-only cookie authentication, password hashing, and RBAC |
| **Multer** | Multipart form handling for citizen & officer image evidence uploads |
| **Nodemailer** | Email OTP verification and citizen-officer correspondence |
| **Node `crypto`** | SHA-256 cryptographic hashing and Proof-of-Work block mining |

### AI, ML & Graph Algorithms
| Technology / Algorithm | Purpose |
| :--- | :--- |
| **`@xenova/transformers` (`roberta-large-mnli`)** | Local zero-shot NLP classification for complaint category, urgency, and spam filtering |
| **`@google/generative-ai` (`gemini-2.5-flash`)** | Officer AI Assistant and Citizen Formal Letter Generator |
| **Dijkstra's Algorithm (Min-Heap)** | Shortest-path routing and downstream contamination tracing |
| **Edmonds-Karp (Max-Flow Min-Cut)** | Pipeline capacity and bottleneck analysis |
| **Haversine Spatial Clustering** | Multi-complaint correlation within configurable radius |

---

## 📁 Project Structure

```text
UIIS---Urban-Issues-Intelligent-System/
├── docs/                       # Documentation & screenshots
├── public/                     # Static public assets
├── server/                     # Node.js / Express backend
│   ├── data/                   # Pipeline topology & PCMC network data
│   ├── models/                 # Local HuggingFace/Xenova model cache
│   ├── scripts/                # DB seeding & network stitching scripts
│   ├── utils/
│   │   ├── contaminationAnalyzer.js  # Spatial clustering & prioritization
│   │   ├── dijkstra.js               # Min-Heap Dijkstra & downstream trace
│   │   ├── maxFlowMinCut.js          # Edmonds-Karp max-flow/min-cut
│   │   └── osmToPipeline.js          # OpenStreetMap to pipeline graph converter
│   ├── ai_service.js           # Local RoBERTa zero-shot classifier
│   ├── gemini_service.js       # Gemini 2.5 Flash assistant & letter generator
│   ├── db.js                   # Database helpers
│   └── index.js                # Express app, routes, auth & blockchain ledger
├── src/                        # React frontend
│   ├── components/
│   │   ├── auth/               # Login & Register (with OTP)
│   │   ├── shared/             # Reusable UI components
│   │   ├── AdminDashboard.jsx
│   │   ├── BlockchainFeature.jsx
│   │   ├── ComplaintForm.jsx
│   │   ├── DashboardPreview.jsx
│   │   ├── GuestReportPage.jsx
│   │   ├── OfficerComplaints.jsx
│   │   ├── PresentationPage.jsx
│   │   ├── UserComplaints.jsx
│   │   └── WaterIntelligenceDashboard.jsx
│   ├── App.jsx                 # Router & role-based route guards
│   ├── AuthContext.jsx         # Authentication state provider
│   └── theme.js                # MUI theme configuration
├── package.json                # Frontend dependencies & scripts
└── vite.config.js              # Vite + mkcert + API proxy config
```

---

## 🔌 Core API Endpoints

| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/send-otp` | Public | Send email OTP for registration |
| `POST` | `/api/auth/register` | Public | Register a new citizen account |
| `POST` | `/api/auth/login` | Public | Authenticate user and set JWT cookie |
| `POST` | `/api/complaints` | Citizen | Submit complaint (AI analysis + PoW hash mining + image upload) |
| `GET` | `/api/complaints` | Authenticated | Fetch complaints (filtered by role) |
| `POST` | `/api/complaints/:id/resolve` | Officer / Admin | Resolve complaint with remarks & evidence photos |
| `POST` | `/api/officer/ask-ai` | Officer / Admin | Query Gemini 2.5 Flash Officer Assistant |
| `GET` | `/api/blockchain/verify` | Authenticated | Verify full SHA-256 complaint ledger integrity |
| `GET` | `/api/data/pipeline` | Public | Retrieve water pipeline graph nodes & edges |
| `POST` | `/api/analysis/correlate` | Authenticated | Spatial clustering of active complaints |
| `POST` | `/api/analysis/route` | Authenticated | Dijkstra shortest path & downstream trace |
| `GET` | `/api/analysis/max-flow` | Authenticated | Edmonds-Karp max-flow & min-cut bottlenecks |
| `POST` | `/api/guest/generate-letter` | Public | Generate formal complaint letter via Gemini |

---

## 🚀 Getting Started

### 1. Prerequisites
- **Node.js** (v18+ recommended)
- **PostgreSQL** (running locally or hosted)
- **Google Gemini API Key** (for Officer AI Assistant & Letter Generator)

### 2. Backend Setup
1. Navigate to the `server` directory and install dependencies:
   ```bash
   cd server
   npm install
   ```
2. Create a `.env` file in `server/` with your configuration:
   ```env
   PORT=5000
   DATABASE_URL=postgres://your_username:your_password@localhost:5432/water_management
   JWT_SECRET=your_secure_jwt_secret
   GEMINI_API_KEY=your_gemini_api_key
   CLIENT_URL=https://localhost:5173
   ```
   *(Optional)* Configure SMTP credentials if using Nodemailer for live OTP emails.
3. Start the backend server:
   ```bash
   npm start
   ```
   *Database tables (`users`, `complaints`, `otp_verifications`, `notifications`, etc.) are automatically initialized on startup.*

### 3. Frontend Setup
1. From the project root directory, install dependencies:
   ```bash
   npm install
   ```
2. Start the Vite development server:
   ```bash
   npm run dev
   ```
3. Open `https://localhost:5173` in your browser.

---

## 👨‍💻 Project Owners & Contributors

This project was designed and developed by:

- **Madhav Khobare**
- **Om Bharambe**
- **Sidhant Mattoo**
- **Atharva Lokhande**

---

## 📄 License

This project is licensed under the **ISC License**.
