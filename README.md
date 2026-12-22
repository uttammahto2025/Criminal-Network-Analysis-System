<<<<<<< HEAD
# React + TypeScript + Vite

This template provides a minimal setup to get React working in Vite with HMR and some Oxlint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the Oxlint configuration

If you are developing a production application, we recommend enabling type-aware lint rules by installing `oxlint-tsgolint` and editing `.oxlintrc.json`:

```json
{
  "$schema": "./node_modules/oxlint/configuration_schema.json",
  "plugins": ["react", "typescript", "oxc"],
  "options": {
    "typeAware": true
  },
  "rules": {
    "react/rules-of-hooks": "error",
    "react/only-export-components": ["warn", { "allowConstantExport": true }]
  }
}
```

See the [Oxlint rules documentation](https://oxc.rs/docs/guide/usage/linter/rules) for the full list of rules and categories.
=======
<div align="center">

# 🕸️ AI-Powered Criminal Network Analysis System

**Transforming Fragmented Crime Records into Actionable Graph Intelligence**

![React](https://img.shields.io/badge/Frontend-React%20%7C%20TypeScript%20%7C%20Vite-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Styling-Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwind-css&logoColor=white)
![FastAPI](https://img.shields.io/badge/Backend-Python%20%7C%20FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

![Status](https://img.shields.io/badge/Status-Active%20Prototype-success?style=flat-square)
![Data](https://img.shields.io/badge/Data-Synthetic%20Only-blue?style=flat-square)
![PRs Welcome](https://img.shields.io/badge/Architecture-Full--Stack%20REST%20API-purple?style=flat-square)

[Overview](#-overview) • [Why This Matters](#-why-this-matters) • [Architecture](#-system-architecture) • [How It Works](#-how-relationship-detection-works) • [Modules](#-core-modules-18) • [Tech Stack](#-tech-stack) • [Setup](#-local-setup) • [Team](#-team)

</div>

---

> **⚠️ Ethical & Data Disclaimer:**  
> All displayed crime intelligence is **synthetic prototype data** created strictly for demonstration purposes. AI-generated insights are **decision-support only** and do not establish guilt. A shared identifier (e.g., phone number or location) represents an **investigative lead**, not proof of criminal activity.

---

## 📌 Overview

Investigators routinely work with siloed, fragmented records—FIRs, phone logs, incident reports, and location histories. Manually connecting dots across thousands of rows is slow, error-prone, and often misses hidden cross-case links.

**AI-Powered Criminal Network Analysis System** is a full-stack intelligence prototype built around a dark-themed command center designed to:
- **Ingest & Structure:** Convert raw, fragmented datasets into clean, relational records.
- **Extract Entities:** Identify key actors and attributes (persons, phone numbers, vehicles, organizations, locations, FIRs).
- **Discover Hidden Links:** Automatically surface cross-case connections via shared identifiers.
- **Visualize Intelligence:** Map relationships inside an interactive **Criminal Network Graph** and a state-wise **India Crime Map**.
- **Assist Decisions:** Highlight suspicious clusters, crime hotspots, and influential entities for faster review.

---

## 🎯 Why This Matters

| Traditional Workflow | With This System |
| :--- | :--- |
| Fragmented CSVs and isolated case files | Unified relational database (`crimeintel.db`) |
| Manual cross-checking of phone numbers & locations | Automated entity linking & shared-ID detection |
| Flat tables that hide network structure | Interactive node-edge Criminal Network Graph |
| Slow state-wise trend comparison | Visual India Crime Map (`Low` / `Medium` / `High` risk) |

---

## 🏗️ System Architecture

    RAW DATA (CSV / Structured Inputs)
       ↓
    DATA VALIDATION & CLEANING
       ↓
    ENTITY EXTRACTION (Persons • Phones • Locations • Vehicles • Orgs • FIRs)
       ↓
    STRUCTURED DATABASE (SQLite)
       ↓
    RELATIONSHIP DETECTION (Shared IDs & Cross-Case Links)
       ↓
    VISUALIZATION & AI INSIGHTS (Network Graph • India Crime Map • Assistant)

---

## 🔗 How Relationship Detection Works

When an authorized investigator uploads structured records, the pipeline normalizes the fields and detects overlapping identifiers across separate cases:

| Name | Phone Number | Location | FIR ID |
| :--- | :--- | :--- | :--- |
| Rahul | `9876543210` | Delhi | `FIR101` |
| Amit | `9876543210` | Mumbai | `FIR102` |

**Detected Lead:** Both records share the phone number `9876543210`. The system automatically connects `FIR101` ↔ `Phone` ↔ `FIR102` inside the **Criminal Network Graph** so investigators can review the link immediately.

---

## 🧩 Core Modules (18)

| Category | Modules Included |
| :--- | :--- |
| **Access & Command Center** | Login & Authentication, Executive Dashboard |
| **Case & Geospatial Intelligence** | FIR Intelligence, Crime Analytics, India Crime Map (`Low` / `Medium` / `High` Risk) |
| **People & Safety Analytics** | Victim Intelligence, Accused Intelligence, Complainant Analytics, Officer Performance, Women Safety Analytics |
| **Network & Graph Analytics** | Entity Intelligence, Criminal Network Analysis, Influencer Analysis |
| **AI, Alerts & Governance** | Suspicious Activity Detection, AI Crime Predictions, AI Investigation Assistant, Reports Center, Settings & Audit Logs |

---

## 🗄️ Database Schema Entities

The relational database (`crimeintel.db`) organizes data across these core entities:
- **Case & System Records:** `FIRs`, `Events`, `Alerts`, `Audit Logs`
- **Extracted Entities:** `Persons`, `Organizations`, `Locations`, `Vehicles`, `Phone Numbers`
- **Roles & Graph Links:** `Victims`, `Accused`, `Complainants`, `Officers`, `Relationships`

---

## 🔒 Security & Ethical Design

- **Authorized Ingestion:** Data uploading and record modifications are restricted to authorized investigators rather than general viewers.
- **Auditability:** System actions are tracked via audit logs for accountability.
- **Privacy First:** Strictly synthetic demonstration data—no real personal information.
- **Human-in-the-Loop:** Risk scores and links are flagged strictly as investigative leads, never proof of guilt.

---

## 🛠️ Tech Stack

### Current Prototype
| Layer | Technologies Used |
| :--- | :--- |
| **Frontend** | React, TypeScript, Vite, Tailwind CSS |
| **Backend** | Python, FastAPI, REST APIs |
| **Database** | SQLite (`crimeintel.db`) |
| **Visualization** | Recharts, Interactive India Crime Map, Network Relationship Graph |

### Planned Roadmap (Future Enhancements)
*(Not yet implemented in the current prototype)*
- **NLP & Unstructured Data:** Named Entity Recognition (NER) and PDF / scanned document extraction.
- **Machine Learning:** Predictive crime pattern detection and advanced graph centrality algorithms.
- **Multi-Source Integration:** Real Call Detail Record (CDR), financial transaction, and social media feeds.
- **Security & Scale:** Production-grade role-based access control (RBAC), secure deployment, and scalable cloud database migration.

---

## 📂 Project Structure

    Criminal-Network-Analysis-System/
    ├── backend/
    │   ├── database.py         # SQLite database connection setup
    │   ├── main.py             # FastAPI REST API endpoints
    │   ├── models.py           # Relational schema models
    │   ├── seed.py             # Synthetic demonstration data seeding
    │   └── crimeintel.db       # Local prototype database
    ├── public/                 # Static assets
    ├── src/
    │   ├── App.tsx             # Core application routing & dashboard modules
    │   ├── App.css             # Custom component styling
    │   ├── index.css           # Global & Tailwind styles
    │   └── main.tsx            # React entry point
    ├── index.html
    ├── package.json
    ├── tsconfig.json
    └── vite.config.ts

---

## 🚀 Local Setup

### 1. Clone the repository
    git clone https://github.com/uttammahto2025/Criminal-Network-Analysis-System.git
    cd Criminal-Network-Analysis-System

### 2. Run the Frontend
    npm install
    npm run dev

Open `http://localhost:5173/` in your browser.

### 3. Run the Backend
    cd backend
    pip install fastapi uvicorn sqlalchemy
    python seed.py
    uvicorn main:app --reload

---

## 🔄 Demonstration Flow

`Login` → `Dashboard` → `FIR Intelligence` → `Data Upload` → `Entity Extraction` → `Relationship Detection` → `Criminal Network Graph` → `Influencer Analysis` → `Suspicious Activity` → `AI Predictions & Assistant` → `Report Generation`

---

## 👥 Team

| Member | Role | Links |
| :--- | :--- | :--- |
| **Uttam Mahto** | Team Leader | [GitHub](https://github.com/uttammahto2025) • [LinkedIn](https://www.linkedin.com/in/uttam-mahto-) |
| **Thandra Lavanya** | Team Member | — |
| **Shaik Ashifa** | Team Member | — |
| **Chinthakayamada Lakshmi Shankar** | Team Member | — |
| **Arakatavemula Tharun Kulayappa** | Team Member | — |
| **T. Pranav** | Team Member | — |

---

<div align="center">

**Built for clear, responsible, data-driven investigative analysis.**

</div>
>>>>>>> 1bcb4337be7ac509d8b7c3b2e365911c9b51450d
