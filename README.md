# Graduation-Project

# Voice Travel Planner (Backend MVP)

## What this project does
This project builds a backend travel planner that:
1. Takes a city name
2. Fetches real Points of Interest (POIs) using OpenStreetMap
3. Converts POIs into a day-wise travel itinerary
4. Ensures outputs are grounded in real data

## Current Features
- POI search using OpenStreetMap (Overpass API)
- Rule-based itinerary builder
- Modular Python backend
- Deterministic and testable outputs

## Why this is important
The system avoids hallucinations by:
- Using public geographic datasets
- Handling missing or unknown data safely
- Separating data retrieval from planning logic

## Next Steps
- Add evaluation checks (feasibility, completeness)
- Add voice input/output
- Add UI layer
