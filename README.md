<div align="center">

# Criminal Network Analysis System

**Transforming Fragmented Crime Records into Actionable Graph Intelligence**

![React](https://img.shields.io/badge/Frontend-React%20%7C%20TypeScript%20%7C%20Vite-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Styling-Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwind-css&logoColor=white)
![FastAPI](https://img.shields.io/badge/Backend-Python%20%7C%20FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

[Overview](#-overview) • [Architecture](#-system-architecture) • [How It Works](#-how-relationship-detection-works) • [Modules](#-core-modules-18) • [Tech Stack](#-tech-stack) • [Setup](#-local-setup)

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

```text
┌───────────────────────────────┐
│   RAW DATA (CSV / Structured) │
└───────────────┬───────────────┘
                ▼
┌───────────────────────────────┐
│  DATA VALIDATION & CLEANING   │
└───────────────┬───────────────┘
                ▼
┌───────────────────────────────┐
│       ENTITY EXTRACTION       │
│ (Persons • Phones • Locations │
│   Vehicles • Orgs • FIRs)     │
└───────────────┬───────────────┘
                ▼
┌───────────────────────────────┐
│   STRUCTURED DATABASE (SQLite)│
└───────────────┬───────────────┘
                ▼
┌───────────────────────────────┐
│    RELATIONSHIP DETECTION     │
│ (Shared IDs & Cross-Case Links)│
└───────────────┬───────────────┘
                ▼
┌───────────────────────────────┐
│  VISUALIZATION & AI INSIGHTS  │
│  • Interactive Network Graph  │
│  • India Crime Heatmap        │
│  • Decision-Support Assistant │
└───────────────────────────────┘
