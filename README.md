<div align="center">

# AI-Powered Criminal Network Analysis System

**Transforming Fragmented Crime Records into Actionable Graph Intelligence**

![React](https://img.shields.io/badge/Frontend-React%20%7C%20TypeScript%20%7C%20Vite-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Styling-Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwind-css&logoColor=white)
![FastAPI](https://img.shields.io/badge/Backend-Python%20%7C%20FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

[Overview](#-overview) • [Architecture](#-system-architecture) • [How It Works](#-how-relationship-detection-works) • [Modules](#-core-modules-18) • [Tech Stack](#-tech-stack) • [Setup](#-local-setup) • [Team](#-team)

</div>

---

> **⚠️ Ethical & Data Disclaimer:**  
> All displayed crime intelligence is **synthetic prototype data** created strictly for demonstration purposes. AI-generated insights are **decision-support only** and do not establish guilt. A shared identifier (e.g., phone number or location) represents an **investigative lead**, not proof of criminal activity.

---

## 📌 Overview

Law enforcement and investigative teams routinely deal with siloed, unstructured records—FIRs, phone logs, incident reports, and location histories. Manually connecting dots across thousands of records is slow and error-prone.

**AI-Powered Criminal Network Analysis System** is a full-stack intelligence prototype featuring a dark-themed command center designed to:
- **Ingest & Structure:** Convert raw, fragmented datasets into clean, relational records.
- **Extract Entities:** Identify key actors and attributes (persons, phone numbers, vehicles, organizations, locations, FIRs).
- **Discover Hidden Links:** Automatically surface cross-case connections via shared identifiers.
- **Visualize Intelligence:** Map relationships inside an interactive **Criminal Network Graph** and a state-wise **India Crime Map**.
- **Assist Decisions:** Highlight suspicious clusters, crime hotspots, and influential entities for investigators.

---

## 🏗️ System Architecture

    RAW DATA (CSV / Structured)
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

## 🔒 Security & Access Design

- **Authorized Ingestion:** Data uploading and record modifications are restricted to authorized investigators rather than general viewers.
- **Auditability:** System actions are tracked via audit logs for accountability.
- **Privacy First:** Strictly synthetic demonstration data—zero real personal information.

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
