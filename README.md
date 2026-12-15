@'
# CivicShield – Urban Flood Intelligence and Response Platform

**CivicShield** is an in-development geospatial decision-support portfolio project. Its goal is to bring urban flood-related geographic information, exposed infrastructure, emergency facilities, and response-planning tools together in an interactive WebGIS application.

> **Project status:** Early development. The repository structure and initial configuration are being prepared. Data processing, spatial analysis, routing, application development, and deployment have not yet been completed.

## 1. Project Purpose

Urban flooding can affect homes, roads, public facilities, and essential services. Geographic information systems can help organize relevant spatial information and make it easier to explore potential exposure and response-planning considerations.

CivicShield is intended to demonstrate how open geospatial data, spatial databases, Python processing, and web mapping can be combined into a single portfolio application.

This project is an educational and technical demonstration. It is **not** a certified flood forecasting, public warning, evacuation, or emergency-response system. It must not be used as the sole basis for real-world safety decisions.

## 2. Planned Capabilities

The following capabilities are planned. They are not yet implemented.

- **Flood susceptibility exploration:** Display and examine selected geographic factors that may contribute to surface-water accumulation or flood susceptibility.
- **Infrastructure exposure:** Explore the spatial relationship between potential flood-susceptibility areas and selected buildings, roads, and public facilities, where reliable data is available.
- **Emergency facility mapping:** Locate relevant facilities such as hospitals, fire stations, and other response-related points of interest.
- **Accessibility and routing:** Experiment with road-network analysis and routes to selected facilities, subject to network-data quality and validation.
- **Incident management:** Provide a prototype workflow for recording, viewing, and managing reported incidents.
- **Interactive WebGIS:** Present geographic layers and project outputs in a browser-based map.
- **Decision-support summaries:** Communicate methods, assumptions, data limitations, and analysis outputs transparently.

## 3. Planned Technology Stack

The intended stack is:

| Component | Planned technologies |
|---|---|
| Frontend | React, TypeScript, MapLibre GL JS |
| Backend | Python, FastAPI |
| Spatial database | PostgreSQL, PostGIS |
| Geospatial processing | GeoPandas, Rasterio, Shapely, GDAL |
| GIS desktop work | QGIS |
| Network analysis | OSMnx, NetworkX |
| Testing | Pytest and frontend testing tools |
| Version control | Git and GitHub |
| Deployment | Docker and suitable hosting services, subject to verified free-tier limits |

Versions and integration choices will be checked during implementation rather than assumed to be compatible.

## 4. Planned System Architecture

The planned data and application flow is:

1. Collect suitable open geospatial datasets and document their sources and licences.
2. Inspect, clean, and process spatial data using Python and GIS tools.
3. Store appropriate spatial tables in PostgreSQL/PostGIS.
4. Develop spatial analysis and road-network workflows.
5. Expose selected functionality through a FastAPI backend.
6. Build a React-based frontend with an interactive MapLibre map.
7. Test the processing, API, map interactions, and application workflows.
8. Publish a portfolio demonstration with documented limitations.

## 5. Study Area

The study area will be finalized after reviewing available open datasets, their geographic coverage, quality, resolution, dates, and licences.

No geographic coverage or analytical result is claimed at this stage.

## 6. Data and Research Principles

CivicShield will follow these principles:

- Prefer documented, legitimate open-data sources.
- Record dataset source, licence, date, geographic coverage, and processing history.
- Check coordinate reference systems and spatial validity before analysis.
- Distinguish observed information from derived indicators and model assumptions.
- Document uncertainty and limitations rather than presenting estimates as verified facts.
- Avoid publishing sensitive information or credentials.
- Do not upload large raw datasets to GitHub by default.

## 7. Repository Structure

```text
CivicShield/
├── frontend/                 # React web application
├── backend/                  # FastAPI application
├── spatial_data/             # Raw, intermediate and processed GIS data
├── data_processing/          # Geospatial processing scripts and notebooks
├── database/                 # PostGIS schema and migrations
├── geospatial_services/      # Styles, routing and tile-related resources
├── tests/                    # Automated tests
├── documentation/            # Architecture, data and methodology notes
├── deployment/               # Deployment and automation configuration
├── screenshots/              # Portfolio screenshots
├── .env.example              # Example environment configuration
├── .gitignore                # Files excluded from Git
└── README.md
```