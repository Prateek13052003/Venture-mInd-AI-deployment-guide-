# 🚀 VentureMind AI – Multi-Agent Startup Incubator

**LIVE LINK **
https://venture-mind-ai-six.vercel.app/

<p align="center">


AI-powered Startup Incubator built using FastAPI, Groq LLM, and Next.js.

Generate startup ideas, business strategies, investor-ready pitches, and downloadable PDF reports using multiple AI agents.

</p>

---

# 📌 Overview

VentureMind AI is a full-stack AI application that simulates a startup incubator.

Instead of relying on a single LLM prompt, the application uses multiple specialized AI agents that collaboratively build a startup from scratch.

The system accepts a startup domain and problem statement from the user and generates:

- Startup Idea
- Business Strategy
- Critical Evaluation
- Optimized Business Plan
- Investor Pitch
- Professional PDF Report

The frontend is built with **Next.js**, while the backend is powered by **FastAPI** and **Groq Llama models**.

---

# 🏗 System Architecture

```

Next.js Frontend
│
▼

FastAPI Backend

│

├── Idea Generator Agent

├── Business Strategist Agent

├── Startup Critic Agent

├── Business Optimizer Agent

└── Investor Pitch Agent

│

▼

Groq LLM API

│

▼

Generated Startup Report

│

▼

PDF Generator

```

---

# ✨ Features

- Multi-Agent AI Workflow
- Startup Idea Generation
- Business Strategy Creation
- Startup Critique
- Business Optimization
- Investor Pitch Generation
- PDF Report Generation
- Responsive Next.js UI
- FastAPI REST API
- Production Deployment
- Groq LLM Integration

---

# 🛠 Tech Stack

## Frontend

- Next.js 16
- React 19
- TypeScript
- Tailwind CSS
- Axios

---

## Backend

- FastAPI
- Python
- Groq API
- ReportLab
- Pydantic

---

## Deployment

- Render
- Vercel
- GitHub

---

# 📂 Project Structure

```

VentureMind-AI/

backend/

app/

agents/

services/

api/

pdf/

schemas/

main.py

frontend/

src/

components/

services/

types/

app/

```

---

# 🤖 AI Agent Workflow

## 1. Idea Generator

Responsible for creating an innovative startup idea from the given domain and problem statement.

Output:

- Startup Name
- Core Idea
- Unique Value Proposition

---

## 2. Business Strategist

Designs a complete business strategy.

Output:

- Business Model
- Revenue Streams
- Target Customers
- Market Analysis

---

## 3. Startup Critic

Analyzes weaknesses.

Output:

- Risks
- Weaknesses
- Improvements

---

## 4. Business Optimizer

Improves the previous business plan.

Output:

- Optimized Strategy
- Better Revenue Model
- Scalability

---

## 5. Investor Pitch Agent

Generates an investor-ready pitch.

Output:

- Executive Summary
- Vision
- Mission
- Market Opportunity
- Financial Model
- Funding Requirement

---

# 📄 PDF Generation

After generating the startup report,

the backend creates a downloadable professional PDF using ReportLab.

Users can download the report directly from the frontend.

---

# 🌐 REST API

## Health Check

GET

```

/health

```

---

## Generate Startup

POST

```

/api/generate-startup

```

Example Request

```json
{
  "startup_domain":"Healthcare",
  "problem_statement":"Medication adherence among elderly patients."
}
```

---

## Download PDF

POST

```

/api/download-pdf

```

---

# ⚙ Local Setup

## Clone Repository

```bash
git clone https://github.com/<username>/VentureMind-AI.git

cd VentureMind-AI
```

---

## Backend

```bash
cd backend

python -m venv .venv

source .venv/bin/activate

pip install -r requirements.txt

python -m uvicorn app.main:app --reload
```

---

## Frontend

```bash
cd frontend

npm install

npm run dev
```

---

# 🌍 Environment Variables

Backend

```
GROQ_API_KEY=your_api_key
```

Frontend

```
NEXT_PUBLIC_API_URL=http://localhost:8000/api
```

---

# 🚀 Deployment Guide

## Backend Deployment (Render)

### Step 1

Push code to GitHub.

---

### Step 2

Create a new Web Service.

Root Directory

```
backend
```

Build Command

```
pip install -r requirements.txt
```

Start Command

```
python -m uvicorn app.main:app --host 0.0.0.0 --port $PORT
```

Environment Variable

```
GROQ_API_KEY=<YOUR_KEY>
```

---

### Challenges Faced

### 1. AutoGen Version Conflict

Initially, the project used Microsoft's AutoGen.

The latest AutoGen versions changed the API significantly.

Instead of spending time rewriting the entire application, the project was redesigned to use direct Groq API calls while preserving the multi-agent architecture.

---

### 2. Render Import Errors

Issue

```
ModuleNotFoundError: No module named 'backend'
```

Cause

The backend was deployed with:

```
Root Directory = backend
```

Python imports had to be updated from

```
from backend.app...
```

to

```
from app...
```

---

### 3. Incorrect Requirements File

Initially,

```
pip freeze
```

generated hundreds of unnecessary packages.

A minimal production requirements.txt was created manually.

---

### 4. CORS Issues

Frontend deployment on Vercel required updating FastAPI CORS settings.

---

### 5. ReportLab Dependency

PDF generation initially failed because ReportLab wasn't included in requirements.txt.

---

# Frontend Deployment (Vercel)

Root Directory

```
frontend
```

Environment Variable

```
NEXT_PUBLIC_API_URL=https://your-render-url/api
```

Deploy.

---

# Future Improvements

- User Authentication
- Database Integration
- Startup History
- Chat-based Startup Refinement
- AI Market Research Agent
- Competitor Analysis
- Financial Forecasting
- SWOT Analysis
- Business Canvas Generator
- Pitch Deck Generator (PPT)
- VC Recommendation Engine
- Multi-language Support
- Docker Deployment
- Kubernetes Support

---

# Learning Outcomes

Through this project I learned

- Multi-Agent AI Design
- FastAPI Development
- Next.js Full Stack Development
- REST API Design
- Production Deployment
- Render Deployment
- Vercel Deployment
- CORS Handling
- PDF Generation
- Environment Variable Management
- GitHub Workflow
- Debugging Production Errors

---

# Demo

Frontend

```
https://your-vercel-url
```

Backend

```
https://your-render-url
```

---

# Author

Prateek Choudhary

```
