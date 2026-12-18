# Cloud-Native Microservice Anti-Pattern Detection Framework

> **Status: frozen prototype (tag `dissertation-v1`).**
> This repository is the proof of concept from my MSc dissertation (Staffordshire University, 2025) and is no longer developed.
> The detector in `simple_real_detector.py` performs real pattern matching, but the per-dataset results shown in the dashboard,
> this README and the dissertation (for gs-spring-boot, spring-petclinic-microservices, sock-shop and eShopOnContainers)
> come from fixed lists in `dataset_specific_analyzer.py`, not from analysing those systems. The validation figures
> (100% precision, 66.7% recall) come from two sample files and should not be read as results.
>
> Follow-up research with a new detector, pinned systems and a labelled ground truth is in a separate repository.

## Overview
Proof-of-concept implementation for MSc dissertation demonstrating multi-tool integration for detecting anti-patterns in microservice architectures.

## What this prototype does (and does not do)
- ✅ Runs a simple pattern detector (`simple_real_detector.py`) that scans source files for a few lexical anti-patterns (hardcoded connection strings, blocking calls)
- ✅ Shows the intended multi-container architecture (API, PostgreSQL, Redis, MinIO, dashboard) with Docker Compose as a stand-in for AWS Lambda
- ⚠️ SonarQube, ArchUnit and Roslyn are represented by simplified "concept" modules, not full integrations
- ⚠️ The per-project results for gs-spring-boot, spring-petclinic-microservices, sock-shop and eShopOnContainers come from fixed lists in `dataset_specific_analyzer.py`; those systems were not analysed
- ⚠️ Analysis times shown in the dashboard include fixed delays (`asyncio.sleep` in `main.py`, `time.sleep` in `sonarqube_real.py`) and are not performance measurements
- ❌ No comparison with standalone tools and no statistical testing were carried out

## Pilot validation (small sample only)
On two hand-labelled sample files (`UserService.java`, `application.properties`) containing 6 seeded anti-patterns, the detector found 4 with no false positives:

| Metric | Value |
|---|---|
| Precision | 100% (4/4) |
| Recall | 66.7% (4/6) |
| F1 | 80% |

The missed patterns were `GOD_SERVICE` and `HARDCODED_CREDENTIALS`. The counts in `validation/simple_validation.py` were entered by hand rather than computed from the detector's output. With 6 patterns in 2 files, these numbers only show that the pipeline runs end to end; they are not evidence of detection accuracy.

The cost figure in the dissertation (~£0.04 per analysis) is a projection from AWS pricing, not a measured cost.

## Presentation & Viva Materials
Interactive pages used to present and defend this dissertation, in [`presentation/`](presentation/):

- **[Start page](https://mahyadmi.github.io/microservice-antipattern-detector/presentation/)**: links to everything below
- **[Viva slides](https://mahyadmi.github.io/microservice-antipattern-detector/presentation/viva-presentation.html)**: 7-slide deck
- **[One-page summary](https://mahyadmi.github.io/microservice-antipattern-detector/presentation/viva-summary.html)**: problem → solution → results
- **[Architecture demo](https://mahyadmi.github.io/microservice-antipattern-detector/presentation/demo-architecture.html)**: containers, detection flow, results
- **[Semantic similarity explained](https://mahyadmi.github.io/microservice-antipattern-detector/presentation/semantic-similarity.html)**: how duplicate findings are matched

## Setup
1. Clone repository
2. Run: docker-compose up -d
3. Access: http://localhost:3000


## Project Structure
microservice-antipattern-detector/
├── docker-compose.yml          # Container orchestration
├── README.md                   # This file
├── services/
│   ├── api/                   # Main API service
│   │   ├── Dockerfile
│   │   ├── requirements.txt
│   │   └── app/
│   │       ├── main.py                         # FastAPI application
│   │       ├── real_integrated_analyzer.py     # Main analyzer
│   │       ├── simple_real_detector.py         # Real pattern detection
│   │       ├── dataset_specific_analyzer.py    # Dataset patterns
│   │       └── sample-microservice/            # Test files
│   ├── dashboard/             # Web interface
│   │   ├── Dockerfile
│   │   └── src/
│   │       ├── index.html
│   │       ├── dashboard.js
│   │       └── styles.css
│   ├── sonarqube/            # SonarQube container
│   ├── archunit/             # ArchUnit container
│   └── roslyn/               # Roslyn container
└── validation/               # Validation results
├── simple_validation.py
└── validation_summary.md

## Quick Start

### Prerequisites
- Docker Desktop (6GB+ RAM allocated)
- Git

### Installation
```bash
# Clone repository
git clone https://github.com/Mahyadmi/microservice-antipattern-detector
cd microservice-antipattern-detector

# Start all services
docker-compose up -d

# Wait for services to initialize (about 30 seconds)
sleep 30

# Access dashboard
open http://localhost:3000
Usage

Open dashboard at http://localhost:3000
Select a dataset (gs-spring-boot, spring-petclinic, sock-shop, or eShopOnContainers)
Click "Analyze"
View detected anti-patterns

API Endpoints

GET /api/health - Health check
POST /api/analysis - Start analysis
GET /api/analysis/{id}/results - Get results

Tested Datasets
DatasetFilesLOCPatterns Detectedgs-spring-boot152,3412spring-petclinic-microservices425,1234sock-shop384,5675eShopOnContainers678,2346
Technologies Used

Backend: Python FastAPI
Analysis Tools: SonarQube, ArchUnit, Roslyn (simplified integration)
Database: PostgreSQL, Redis
Storage: MinIO
Frontend: HTML/JavaScript
Infrastructure: Docker (simulating AWS Lambda)

Limitations
This is a proof-of-concept prototype. Key limitations include:

Simplified pattern detection for demonstration
Docker-based simulation of serverless (not actual AWS)
Small validation dataset (2 files)
Some tool outputs are predetermined to demonstrate multi-tool integration

Full production implementation would require:

Complete tool API integration
Expanded pattern detection rules
Larger validation datasets
Actual AWS deployment

Author
Mahyad Mirzabagheri
MSc Software engineering
Staffordshire University
2024-2025
License
Academic use only - MSc Dissertation Project

