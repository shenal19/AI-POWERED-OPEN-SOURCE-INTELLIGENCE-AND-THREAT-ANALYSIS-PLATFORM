# AEGIS — AI-Powered Open-Source Intelligence & Threat Analysis Platform

<p align="center">
  <strong>A Multimodal AI Platform for Intelligent Threat Detection, Intelligence Correlation & Explainable Risk Assessment</strong>
</p>

<p align="center">
  <a href="https://aegis-intelligence.aegis-threat-platform.workers.dev">
    <strong>🌐 LIVE DEPLOYMENT — ACCESS AEGIS</strong>
  </a>
</p>

---

## 🚀 Overview

AEGIS (AI-Powered Open-Source Intelligence and Threat Analysis Platform) is an AI-driven multimodal intelligence platform designed to combine **video intelligence, Open-Source Intelligence (OSINT), Natural Language Processing (NLP), geospatial analysis, threat fusion, and explainable AI** to identify, correlate, and assess potential security threats.

The platform follows a modular and security-focused architecture in which individual intelligence modules process heterogeneous data sources and contribute structured intelligence to a centralized **Threat Fusion and Analysis Engine**.

The objective is to transform fragmented intelligence from surveillance systems, public information sources, textual reports, and geospatial datasets into actionable, explainable threat insights.

## 🌐 Live Deployment

**Production URL:**  
https://aegis-intelligence.aegis-threat-platform.workers.dev

The application is deployed using Cloudflare Workers with Cloudflare D1 as its database.

| Component | Deployment |
|---|---|
| Frontend | Cloudflare Workers Static Assets |
| Backend API | Cloudflare Workers |
| Database | Cloudflare D1 |
| API Health | `/api/health` |
| Hosting | Cloudflare Workers.dev |

### API Health Check

```http
GET /api/health
```

The deployed health endpoint has been verified to return:

```json
{
  "status": "ok",
  "service": "AEGIS API",
  "database": "connected"
}
```

## 🏗️ System Architecture

Modern security monitoring systems generate large volumes of heterogeneous data from:

- Surveillance and camera feeds
- Weapon detection systems
- Person detection systems
- Fire and smoke detection
- Crowd monitoring
- Multi-object tracking
- News and publicly available information
- Open-source incident reports
- Geospatial information
- Textual intelligence

Analyzing these sources independently can result in fragmented intelligence.

AEGIS addresses this challenge through a unified multimodal intelligence pipeline.

### Architecture Diagram

```text
                         ┌─────────────────────────┐
                         │       DATA SOURCES      │
                         └────────────┬────────────┘
                                      │
                    ┌─────────────────┴─────────────────┐
                    │                                   │
                    ▼                                   ▼
          ┌───────────────────┐               ┌───────────────────┐
          │ VIDEO INTELLIGENCE│               │ OSINT INTELLIGENCE│
          └─────────┬─────────┘               └─────────┬─────────┘
                    │                                   │
       ┌────────────┼────────────┐                      ▼
       │            │            │             ┌───────────────────┐
       ▼            ▼            ▼             │ OSINT Collection  │
 ┌──────────┐ ┌──────────┐ ┌────────────┐      │ News / RSS / Web  │
 │ Weapon   │ │ Person   │ │ Fire/Smoke │      └─────────┬─────────┘
 │Detection │ │Detection │ │ Detection  │                │
 │  YOLO    │ │  YOLO    │ │    YOLO    │                ▼
 └────┬─────┘ └────┬─────┘ └────────────┘      ┌───────────────────┐
      │            │                           │  NLP Intelligence │
      └──────┬─────┘                           │                   │
             │                                 │ • Entity Extract  │
             ▼                                 │ • Sentiment       │
     ┌──────────────────┐                      │ • Threat Classify │
     │    ByteTrack     │                      └─────────┬─────────┘
     │ Multi-Object     │                                │
     │    Tracking      │                                │
     │                  │                                │
     │ • Object IDs     │                                │
     │ • Track History  │                                │
     │ • Movement       │                                │
     └────────┬─────────┘                                │
              │                                          │
              ▼                                          │
     ┌──────────────────┐                                │
     │ Crowd Counting   │                                │
     │ & Scene Analysis │                                │
     └────────┬─────────┘                                │
              │                                          │
              └──────────────────┬───────────────────────┘
                                 │
                                 ▼
                    ┌──────────────────────────┐
                    │     THREAT FUSION        │
                    │         ENGINE           │
                    │                          │
                    │ • Event Correlation      │
                    │ • Multimodal Fusion      │
                    │ • Confidence Aggregation │
                    │ • Temporal Correlation   │
                    └────────────┬─────────────┘
                                 │
                                 ▼
                    ┌──────────────────────────┐
                    │   GEOSPATIAL ANALYSIS    │
                    │                          │
                    │ • Event Mapping          │
                    │ • Spatial Correlation   │
                    │ • Hotspot Detection      │
                    │ • Location Intelligence  │
                    └────────────┬─────────────┘
                                 │
                                 ▼
                    ┌──────────────────────────┐
                    │    EXPLAINABLE AI        │
                    │      DECISION LAYER      │
                    │                          │
                    │ • SHAP                   │
                    │ • Feature Importance     │
                    │ • Evidence Attribution   │
                    │ • Decision Explanation   │
                    └────────────┬─────────────┘
                                 │
                                 ▼
                    ┌──────────────────────────┐
                    │       THREAT INDEX       │
                    │                          │
                    │ • Risk Score             │
                    │ • Threat Level           │
                    │ • Confidence             │
                    │ • Severity               │
                    │ • Evidence               │
                    └────────────┬─────────────┘
                                 │
                                 ▼
                    ┌──────────────────────────┐
                    │       SECURE API         │
                    │                          │
                    │   FastAPI / REST API     │
                    └────────────┬─────────────┘
                                 │
                                 ▼
                    ┌──────────────────────────┐
                    │        DASHBOARD         │
                    │                          │
                    │ • Threat Monitoring      │
                    │ • Video Intelligence     │
                    │ • Geospatial Maps        │
                    │ • Threat Explanations    │
                    └──────────────────────────┘
```

## 🧠 Core Intelligence Modules

### 1. Video Intelligence

Designed to process video streams and identify security-related objects and activities.

**Technologies:**
- YOLOv11
- OpenCV
- ByteTrack
- Python

**Planned capabilities:**
- Weapon detection
- Person detection
- Fire and smoke detection
- Multi-object tracking
- Object ID assignment
- Crowd counting
- Movement and scene analysis

### 2. OSINT Intelligence

Collects publicly available intelligence from external information sources.

**Planned capabilities:**
- News intelligence collection
- RSS feed processing
- Public incident reporting
- Event extraction
- Location-based intelligence
- Incident correlation

**Current implementation:** GDELT-based OSINT search functionality is included in the starter application.

### 3. Natural Language Processing

Processes textual intelligence and extracts useful information from unstructured reports.

**Capabilities:**
- Named Entity Recognition
- Sentiment analysis
- Threat classification
- Keyword extraction
- Contextual intelligence extraction

### 4. Geospatial Intelligence

Provides spatial context to intelligence events and supports geographic analysis.

**Capabilities:**
- Location-based event mapping
- Spatial correlation
- Geographic filtering
- Hotspot identification
- Location intelligence

### 5. Threat Fusion Engine

The central intelligence processing layer combines structured information from different intelligence sources.

**Capabilities:**
- Event correlation
- Multimodal intelligence fusion
- Confidence aggregation
- Temporal correlation
- Threat prioritization

### 6. Explainable AI

Provides transparency into how the system evaluates potential threats.

**Capabilities:**
- SHAP-based feature importance
- Evidence attribution
- Decision explanations
- Risk factor identification
- Explainable threat scoring

### 7. Threat Index

Generates structured threat assessments based on available intelligence.

| Indicator | Description |
|---|---|
| Risk Score | Numerical threat assessment |
| Threat Level | Categorized threat severity |
| Confidence | Confidence in the assessment |
| Severity | Estimated incident seriousness |
| Evidence | Supporting intelligence records |

Threat assessments are intended to support human analysts rather than independently determine real-world security actions.

## 💻 Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React, TypeScript, Vite |
| Backend API | Cloudflare Workers, TypeScript |
| Database | Cloudflare D1, SQLite |
| Video Intelligence | Python, YOLOv11, OpenCV |
| Object Tracking | ByteTrack |
| OSINT | GDELT, RSS, public information sources |
| NLP | spaCy, NLP models |
| Machine Learning | Scikit-learn |
| Explainable AI | SHAP |
| Geospatial Analysis | GIS, geospatial processing |
| Deployment | Cloudflare Workers |

## 📊 Current Implementation Status

AEGIS is being developed incrementally through modular integration.

| Module | Current status |
|---|---|
| React + TypeScript frontend | Deployed |
| Cloudflare Worker API | Deployed |
| D1 database | Connected |
| Database event and location tables | Initialized |
| API health monitoring | Verified |
| GDELT OSINT search | Included in starter |
| Event management | Included in starter |
| Rule-based threat assessment | Included in starter |
| Evidence explanations | Included in starter |
| YOLOv11 video inference | Integration pending |
| ByteTrack integration | Integration pending |
| Advanced NLP pipeline | Integration pending |
| Multimodal threat fusion | Further integration pending |
| SHAP-based explanations | Integration pending |
| Advanced GIS analytics | Further integration pending |

*The live deployment currently represents the Cloudflare-hosted starter application and its implemented features. The remaining intelligence modules are part of the planned full platform architecture.*

## ⚙️ Local Installation

### Prerequisites

- Node.js
- npm
- Cloudflare account
- Wrangler CLI

### Clone the Repository

```bash
git clone https://github.com/shenal19/AI-POWERED-OPEN-SOURCE-INTELLIGENCE-AND-THREAT-ANALYSIS-PLATFORM.git

cd AI-POWERED-OPEN-SOURCE-INTELLIGENCE-AND-THREAT-ANALYSIS-PLATFORM
```

### Install Dependencies

```bash
npm install
```

### Run Development Server

```bash
npm run dev
```

### Build for Production

```bash
npm run build
```

### Authenticate with Cloudflare

```bash
npx wrangler login
```

### Deploy

```bash
npm run deploy
```

## 🗄️ Database Configuration

AEGIS uses Cloudflare D1 for persistent storage.

The deployed database binding is configured in `wrangler.jsonc`.

Example:

```json
{
  "d1_databases": [
    {
      "binding": "DB",
      "database_name": "aegis-db",
      "database_id": "<YOUR_DATABASE_ID>",
      "migrations_dir": "migrations"
    }
  ]
}
```

Apply remote migrations:

```bash
npx wrangler d1 migrations apply aegis-db --remote
```

## 🔌 API Health Endpoint

The deployed API health endpoint is:

```text
https://aegis-intelligence.aegis-threat-platform.workers.dev/api/health
```

It verifies API availability and database connectivity.

## 🔐 Security Considerations

- Use environment secrets for sensitive API credentials.
- Avoid exposing private intelligence data.
- Validate and sanitize incoming API requests.
- Apply authentication and authorization to protected operations.
- Restrict access to sensitive surveillance information.
- Maintain audit logs for important operations.
- Treat automated threat assessments as decision-support outputs requiring human review.

## 🎯 Project Objectives

1. Develop a unified multimodal intelligence platform.
2. Integrate computer vision and video intelligence.
3. Collect and process open-source intelligence.
4. Extract contextual information using NLP.
5. Correlate events across multiple intelligence sources.
6. Perform geospatial intelligence analysis.
7. Generate explainable threat assessments.
8. Deliver intelligence through an interactive dashboard.
9. Maintain a scalable and modular deployment architecture.

## 🚀 Future Enhancements

- Real-time CCTV stream integration
- Full YOLOv11 inference pipeline
- ByteTrack-based multi-object tracking
- Advanced crowd behaviour analysis
- Real-time OSINT collection
- Advanced NLP threat classification
- Multimodal event correlation
- GIS hotspot visualization
- SHAP-based explainable intelligence
- Analyst feedback and investigation workflows

## 👨‍💻 Project Repository

**GitHub:**  
https://github.com/shenal19/AI-POWERED-OPEN-SOURCE-INTELLIGENCE-AND-THREAT-ANALYSIS-PLATFORM

**Live Application:**  
https://aegis-intelligence.aegis-threat-platform.workers.dev

---

<p align="center">
  <strong>AEGIS — Transforming fragmented information into explainable intelligence.</strong>
</p>
