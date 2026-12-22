# Criminal-Network-Analysis-System

![React](https://img.shields.io/badge/Frontend-React%20%7C%20TypeScript%20%7C%20Vite-61DAFB?style=flat-square&logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Styling-Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwind-css&logoColor=white)
![FastAPI](https://img.shields.io/badge/Backend-Python%20%7C%20FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

An end-to-end intelligence analytics prototype designed to transform fragmented, raw crime-related records into structured entities, detect hidden cross-record relationships, and visualize interconnected criminal networks through an interactive dark-themed dashboard.

> **Disclaimer:** All displayed crime intelligence is synthetic prototype data. AI-generated insights are for decision-support only and do not establish guilt. A shared identifier (e.g., phone number or location) represents an investigative lead, not proof of criminal activity.

---

## Problem & Solution

**The Problem:** Law enforcement and investigative teams often deal with siloed, unstructured records (FIRs, phone logs, location data, and incident reports), making it difficult and time-consuming to spot hidden links across cases.

**The Solution:** This platform implements a structured ingestion-to-insight pipeline that validates raw data, extracts core entities (persons, phone numbers, locations, vehicles, organizations, FIRs), maps shared identifiers into an interactive relationship graph, and surfaces high-risk clusters and hotspots for faster decision-making.

---

## System Architecture & Pipeline

```text
RAW DATA (CSV / Structured Inputs)
        ↓
DATA VALIDATION & CLEANING
        ↓
ENTITY EXTRACTION (Persons, Phones, Locations, FIRs, Vehicles, Orgs)
        ↓
STRUCTURED DATABASE (SQLite)
        ↓
RELATIONSHIP DETECTION (Shared Identifiers & Cross-Case Links)
        ↓
INTERACTIVE NETWORK GRAPH & INDIA CRIME MAP
        ↓
AI-ASSISTED INSIGHTS & INVESTIGATION DECISION SUPPORT
