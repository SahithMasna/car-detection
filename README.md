# AutoPulse (`car_detection`)

> **Mobile Sensor-Driven Vehicle Health & Damage Triage**  
> *Yugmora 26 — Track 02: Superpowers in Your Pocket*

AutoPulse turns any smartphone into a first-pass mechanic and inspection log. By combining 5-second engine/cabin audio clips, panel-tagged photos, and a longitudinal **Vehicle Wellness Timeline** backed by **Serverpod 4** and **PostgreSQL**, owners and reviewers can catch issues early and track changes over time.

> **Disclaimer:** *AI-assisted triage — not a certified mechanical or insurance appraisal.*

---

## Live Deployment

- **Web App:** [https://car-detection.serverpod.space](https://car-detection.serverpod.space)
- **API Endpoint:** `https://car-detection.api.serverpod.space`

---

## Problem Statement

Early vehicle issues often go unnoticed until they become expensive because:
- **Slow & costly checks:** Professional inspections aren't practical for daily checks, used-car walks, or quick fleet handoffs.
- **Static forms miss reality:** Text boxes can't capture an engine knock, belt whine, or a new crease on a door panel.
- **No baseline over time:** Without vehicle-specific history, owners and buyers can't tell whether a sound or dent is new or normal.

---

## Key Features

- **Vehicle Garage & Seed Data:** Create and manage vehicles, with idempotent demo seeding (`Daily Commuter` and `Weekend Hauler`).
- **Multi-Modal Sensor Capture:** Guided camera walk-around (panel-tagged photos: front, rear, left, right, engine bay, cabin) and 5-second engine/cabin audio recording with pre-permission explainers.
- **Vehicle Wellness Timeline:** Chronological log of `InspectionSession` records and `DamageFinding` cards persisted in PostgreSQL.
- **Human-in-the-Loop Triage:** Reviewers can **Confirm**, **Dismiss**, or **Override Severity** (`low`, `medium`, `high`, `critical`) on every flagged item.
- **Server-Side AI with Deterministic Fallback:** `TriageService` optionally reads `session.passwords['geminiApiKey']` strictly on the server (never in Flutter or Git) and falls back deterministically when no key is configured or the API is unavailable.
- **Role-Safe Access Control:** `AccessGuard` supports unauthenticated demo access (`ownerId == null`) while isolating authenticated users.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Client** | Flutter, Riverpod (`car_detection_flutter`) |
| **Backend** | Serverpod 4.2.0 (`car_detection_server`, `car_detection_client`) |
| **Database** | PostgreSQL (`vehicle`, `inspection_session`, `damage_finding`) |
| **Storage** | Serverpod Cloud Storage (raw audio & panel photos) |
| **Deployment** | Serverpod Cloud |

---

## Repository Structure

```text
.
├── car_detection_server/   # Serverpod 4 backend, endpoints, models, migrations & TriageService
├── car_detection_client/   # Generated Serverpod client library (do not hand-edit)
├── car_detection_flutter/  # Flutter web/mobile app with Riverpod state management
├── .github/workflows/      # CI/CD workflows
├── .appstudio/             # Serverpod App Studio config
├── .scloudignore           # Serverpod Cloud ignore rules
└── pubspec.yaml            # Workspace configuration
