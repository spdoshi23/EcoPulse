# EcoPulse
# EcoPulse India — Local Environmental Issue Reporting & Action Tracker

**Live Demo:** https://spdoshi23.github.io/EcoPulse/  
**Repository:** https://github.com/spdoshi23/EcoPulse  
**Problem Statement:** PS 06 — Local Environmental Issue Reporting & Action Tracker

---

## Overview

**EcoPulse India** is a 24-city civic-tech environmental prototype designed to help citizens report local environmental hazards, prevent duplicate municipal dispatches, and track remediation from initial submission to resolution. Covering **24 major Indian cities** and **280+ localities**, the platform combines an interactive multi-layer map, geospatial duplicate detection, structured verification tracking, community prioritization, and locality-specific AI remediation plans inside a lightweight, single-file web application.

> **Prototype & Demo Data Notice:** EcoPulse India is a 24-city functional prototype using simulated environmental records stored locally in the browser (`localStorage`). It is not connected to live municipal databases or real-time IoT sensors. Severity tagging runs on transparent client-side keyword rules (demo), and optional live AI diagnostics use the Gemini API with structured built-in fallbacks.

---

## Problem Statement Coverage (PS 06)

| Requirement | Implementation in EcoPulse India |
| :--- | :--- |
| **Report with Category, Description & Photo** | 6 hazard categories, rich descriptions, interactive map pin placement, photo upload/selection, and safe SVG fallbacks. |
| **Auto-Tag Severity** | Client-side **Rule-Based Severity Suggestion (Demo)** evaluates hazard keywords as the user types to suggest `Critical`, `High`, `Medium`, or `Low` priority. |
| **Flag Duplicate Reports** | **Haversine geospatial distance detection** flags existing reports within a **1.5 km** radius in the same category, alongside **22 pre-flagged duplicate clusters** and one-click Official cluster merging. |
| **Community Support (Anti-Spam)** | Citizens facing the same hazard can click **Like / Same Issue** directly on cards, dossiers, the Action Ledger, or inside the duplicate warning modal instead of filing redundant tickets. |
| **Dashboard & Map Tracking** | Interactive 5-layer Leaflet map, unified National Impact analytics dashboard, searchable Action Ledger, verification evidence logs, and CSV export. |

---

## Key Features

### 1. Interactive 24-City Live Atlas
* **Five Map Modes:** Switch between **Satellite** (Esri World Imagery with Boundaries & Places), **Streets** (OpenStreetMap), **Terrain** (OpenTopoMap), **Dark** (CARTO Dark Matter), and an offline **Vector** India Atlas—all with visible, compliant map attribution.
* **Smart Zoom & City Drill-Down:** View city-level clusters at the national scale and smoothly fly into individual locality pins, impact zones, and duplicate-link arcs.
* **City Selector & Focus Card:** Jump directly to any of the 24 covered cities or filter by region (North, South, West, East, Central, Northeast) to inspect city-level metrics.

### 2. AI Locality Analysis & Solution Plan
* **Locality-Specific Diagnostics:** Every reported locality includes a structured analysis outlining the core environmental problem, key root causes, and the relevant city-level nodal civic or pollution authority.
* **4-Part Remediation Roadmap:** Breaks down solutions into Immediate Actions (0–7 Days), Short-Term Interventions (1–3 Months), Long-Term Infrastructure Fixes (3–12 Months), and Local Citizen Actions.
* **Live Gemini AI + Instant Fallback:** Supports on-demand generation via the Gemini API with `localStorage` caching, plus an **AI City Brief** inside the Floating City Focus Card for city-wide synthesis.

### 3. Haversine Duplicate Detection & Like / Same Issue System
* **1.5 km Proximity Check:** Automatically calculates geodesic distance using the Haversine formula before a new complaint is submitted.
* **One-Click Support:** Prompts users to hit **Like on Existing Complaint Instead** when a nearby matching issue already exists.
* **Priority Sorting:** Persists likes in `localStorage` and allows sorting by **Most Liked** in both the Field Explorer and Action Ledger.

### 4. Verification Metadata & 5-Stage Civic Action Pipeline
* **Citizen vs. Official (Demo) Mode:** Toggle roles in the navigation bar to view citizen reporting tools or official triage controls.
* **5-Stage Status Tracking:** Advance any complaint through `Reported -> Verified -> Dispatched -> In Progress -> Resolved` with official action notes.
* **Verification & Evidence Log:** Every record tracks `verifiedBy`, `verifiedAt`, and `evidenceSummary`, displayed in the Issue Dossier, Action Ledger, and exported CSV files.

### 5. Unified National Impact Dashboard & Action Ledger
* **Single Source of Truth:** All KPIs, category breakdowns, severity distributions, resolution pipeline bars, and city cards compute from the same unified metrics engine, displaying exact `numerator / denominator (%)` totals everywhere.
* **Action Ledger & Export:** Filter by city, category, severity, or status; search by locality or ID; and export filtered records to **CSV**.
* **Light & Dark Theme:** Full theme toggle with synchronized UI and map contrast.

---

## Covered Cities (24-City Prototype)

Bengaluru, Delhi NCR, Mumbai, Chennai, Hyderabad, Kolkata, Pune, Ahmedabad, Jaipur, Lucknow, Kochi, Guwahati, Indore, Chandigarh, Visakhapatnam, Kanpur, Patna, Surat, Bhopal, Nagpur, Coimbatore, Vadodara, Bhubaneswar, and Thiruvananthapuram.

---

## System Workflow

```text
Citizen Submits Report (Location Pin + Category + Description + Photo)
        |
        v
Rule-Based Severity Suggestion (Critical / High / Medium / Low)
        |
        v
Haversine Geospatial Check (Within 1.5 km & Same Category?)
   |-- Yes --> Flag Duplicate -> Option to "Like / Same Issue" or Link to Cluster
   |-- No  --> Publish Pin to Live Atlas & Save to LocalStorage
        |
        v
AI Locality Analysis & Solution Plan (Root Causes + 4-Stage Roadmap + Civic Authority)
        |
        v
Official (Demo) Triage (Verify Evidence -> Dispatch -> In Progress -> Resolved)
        |
        v
Unified National Impact Dashboard & CSV Action Ledger