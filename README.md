# SetuVia AI - Backend Service

SetuVia AI is an AI-powered travel concierge platform focused on Goa. This repository houses the FastAPI backend service responsible for dataset querying, rule-based recommendation scoring, Haversine geographic clustering, and structured LLM itinerary generation.

## Project Structure

```
setuvia-backend/
├── app/
│   ├── api/          # FastAPI routes & endpoints
│   ├── core/         # Settings & security configuration
│   ├── db/           # MongoDB Motor async driver connection
│   ├── engine/       # Rule-based filter, scoring, distance math
│   ├── models/       # Pydantic schemas for requests, responses & domain
│   ├── services/     # Recommendation & LLM service orchestrators
│   └── main.py       # FastAPI application entry point
├── tests/            # Pytest test suite
├── .env.example      # Environment variable template
├── .gitignore        # Git ignore rules
└── requirements.txt  # Python dependencies
```

## Quick Start

1. Create a Python virtual environment:
   ```bash
   python -m venv .venv
   ```
2. Activate the virtual environment:
   - Windows: `.venv\Scripts\activate`
   - Linux/macOS: `source .venv/bin/activate`
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Copy environment file:
   ```bash
   cp .env.example .env
   ```
5. Run development server:
   ```bash
   uvicorn app.main:app --reload --port 8000
   ```
## Team & Contributions

- **Tushar Tyagi ([@tushartyagi0706](https://github.com/tushartyagi0706))** — Project Lead & Backend / Full-Stack Integration  
  FastAPI APIs, validation, system architecture, and frontend–backend integration.

- **Riddhi Sharma ([@sharmaariddhi12](https://github.com/sharmaariddhi12))** — Team Lead & Frontend Development  
  React UI, Traveller Flow, Stay Discovery, Itinerary, and Host Dashboard.

- **Sakshi Singh ([@Sakshi-Singh-17](https://github.com/Sakshi-Singh-17))** — Database & Data Management  
  MongoDB Atlas, travel datasets, data cleaning, and database management.

- **Tanisha Rawat ([@tanisharwt10](https://github.com/tanisharwt10))** — AI & Recommendation Engine  
  Recommendation Engine, Gemini integration, itinerary generation, and modification.
