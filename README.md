# KhidmatAI — AI Welfare Support Navigation Platform

> **The right support should not depend on knowing where to look.**

KhidmatAI is an AI-powered welfare support navigation platform built for Pakistan.

It helps people discover relevant welfare programs, ask questions in natural language, understand eligibility requirements, find nearby support facilities, and move from **“Mujhe help chahiye”** to **“Yeh meri next step hai.”**

KhidmatAI is designed as a source-first and action-oriented platform rather than a generic chatbot.

---

## Live Demo

**Live:**  
https://khidmatai-hackathon-project.onrender.com/

**GitHub:**  
https://github.com/foziaali1122/KhidmatAI_Hackathon_Project

---

# The Problem

People in Pakistan often need support related to:

- Education and scholarships
- Healthcare
- Financial assistance
- Food support
- Employment
- Disability support
- Zakat and charity
- Disaster relief
- Community services

However, information is often scattered across different organizations, websites, offices, and service providers.

A person may not know:

- Which program is relevant
- Whether they may qualify
- What documents are required
- Where to apply
- Which organization provides the support
- Where the nearest support center is
- Which source should be trusted

KhidmatAI aims to simplify this discovery process.

---

# Solution

KhidmatAI provides one starting point for welfare support discovery.

A user can:

1. Ask the AI Assistant naturally
2. Discover relevant welfare programs
3. Understand eligibility requirements
4. View official sources
5. Find nearby support facilities
6. Identify practical next steps

The platform also includes organization and administration workflows to support a larger welfare ecosystem.

---

# Key Features

## AI Welfare Assistant

Users can ask questions in:

- English
- Urdu
- Roman Urdu

Example:

> “Mene Larkana se intermediate complete kiya hai aur ab Karachi mein university admission lena chahti hoon. Mujhe scholarships ke bare mein batao.”

KhidmatAI interprets the user's situation and searches relevant welfare information.

---

## Welfare Program Discovery

Users can explore programs across categories such as:

- Education
- Healthcare
- Financial Aid
- Food Support
- Employment
- Disability
- Zakat & Charity
- Disaster Relief
- Community Support

Programs contain structured information such as eligibility, support details, application information, and source links where available.

---

## Eligibility Guidance

KhidmatAI helps users understand whether they may qualify for a program based on available criteria.

Possible factors include:

- Age
- Education
- Location
- Income / financial condition
- Program-specific requirements

KhidmatAI provides guidance rather than claiming official approval.

Final eligibility and approval remain with the relevant organization.

---

## Nearby Help

KhidmatAI can discover nearby support facilities and services.

The location workflow uses:

- OpenStreetMap
- Overpass API
- Nominatim geocoding

Supported facility categories can include:

- Hospitals
- Clinics
- Pharmacies
- Welfare / social facilities
- Community centers
- Universities
- Colleges

The system is designed to discover location-aware support around Pakistani cities.

---

## Source-First Information

KhidmatAI is designed to prioritize trustworthy information.

The system can combine:

- Structured local welfare records
- Official-source information
- Web search evidence
- AI-generated explanations

When fresh web verification is needed, the system can use official-source search.

---

## Organization Support

Organizations can have a separate workflow to share their:

- Programs
- Opportunities
- Support information
- Organizational details

This creates a path for expanding the platform beyond manually maintained records.

---

## Admin Dashboard

The admin side is designed for platform governance and management.

Administrators can manage areas such as:

- Welfare programs
- Organizations
- Content
- Approvals
- Facilities
- Platform activity
- Analytics

---

# AI / Agentic Architecture

KhidmatAI uses a **LangGraph-based agentic workflow** rather than a simple single API call.

### High-level workflow

```text
User Query
     |
     v
LangGraph Agent Workflow
     |
     v
Local SQLite Retrieval
     |
     +----------------------+
     |                      |
 Strong matches        Low confidence
     |                      |
     |                      v
     |                Tavily Search
     |                      |
     +----------+-----------+
                |
                v
        Evidence / Context
                |
                v
          LLM Synthesis
                |
        +-------+-------+
        |       |       |
     Gemini   Qwen    Groq
    Primary  Backup  Fallback
        |       |       |
        +-------+-------+
                |
                v
       Safe Final Response
                |
                v
 Programs + Sources + Next Steps
```

LangGraph Workflow

The current agent workflow includes major stages such as:

Local welfare data retrieval
Confidence evaluation
Conditional web search
Evidence enrichment
LLM response synthesis
Fallback handling
Final response generation
AI Model Strategy

KhidmatAI uses multiple model providers for resilience.

Primary — Google Gemini

Gemini is used as the primary AI generation model.

Secondary / Tertiary — Alibaba Cloud DashScope / Qwen

The agent supports Qwen models through Alibaba Cloud DashScope.

This provides additional model options and a fallback path.

Fallback — Groq

Groq is used as another fallback provider for fast inference when earlier model providers are unavailable.

Fallback strategy
Gemini
   ↓ failure
Qwen / DashScope
   ↓ failure
Groq
   ↓ failure
Verified / deterministic response mode

This architecture is designed to prevent the user from receiving an empty response simply because one AI provider fails.

Retrieval Architecture

KhidmatAI uses a retrieval-oriented approach.

Structured Knowledge

The project contains structured JSON data and SQLite-backed welfare records.

Examples include:

Programs
Welfare schemes
Universities
Hospitals
Assistance records
Dynamic welfare information
Admin data
Semantic Retrieval

The project also includes support for semantic/vector retrieval using:

ChromaDB
Sentence Transformers

Semantic retrieval can help connect user queries with relevant knowledge beyond simple keyword matching.

Web Evidence

When local confidence is low, the system can enrich the response using Tavily web search.

The web-search workflow is designed to prioritize official and trustworthy sources where possible.

Technology Stack
Frontend
HTML5
CSS3
Vanilla JavaScript
Backend
Python
FastAPI
Uvicorn
Pydantic
AI
Google Gemini
Alibaba Cloud DashScope
Qwen
Groq
Agentic AI
LangGraph
Retrieval
SQLite structured knowledge base
ChromaDB
Sentence Transformers
Retrieval-based context generation
Web Search
Tavily Search API
Requests
Geospatial / Nearby Support
OpenStreetMap
Overpass API
Nominatim
Configuration
python-dotenv
Environment variables
Data
JSON
SQLite
Deployment
Render
Uvicorn
.env configuration
Project Structure
KhidmatAI_Hackathon_Project/
│
├── KhidmatAI_Landing_page-main/
│   └── Landing page assets / content
│
├── backend/
│   ├── __init__.py
│   ├── admin.py
│   ├── agent.py
│   ├── database.py
│   ├── geo_scraper.py
│   └── main.py
│
├── data/
│   ├── admin_data.json
│   ├── aid_and_support.json
│   ├── assistance.json
│   ├── dynamic_welfare.json
│   ├── hospitals.json
│   ├── programs.json
│   ├── universities.json
│   └── welfare_programs.json
│
├── frontend/
│   ├── assets/
│   ├── uploads/
│   ├── admin.css
│   ├── admin.html
│   ├── admin.js
│   ├── auth.js
│   ├── chat.html
│   ├── chat.js
│   ├── dashboard.html
│   ├── dashboard.js
│   ├── index.html
│   ├── khidmat.css
│   ├── khidmatai-logo.png
│   ├── landing.js
│   ├── login.html
│   ├── org.html
│   ├── org.js
│   └── register.html
│
├── .env.example
├── .gitignore
├── ARCHITECTURE.md
├── README.md
├── REPORT.md
└── requirements.txt
Core Backend Modules
backend/main.py

Main FastAPI application and API routing layer.

backend/agent.py

LangGraph-based agentic workflow responsible for:

Welfare retrieval
Confidence checking
Web search
AI synthesis
Model fallback
backend/database.py

Handles structured welfare data and SQLite database operations.

backend/geo_scraper.py

Collects location-aware support facilities using OpenStreetMap services and stores relevant facility information.

backend/admin.py

Administrative functionality and management logic.

Data Sources / Knowledge

KhidmatAI works with structured local data and external evidence.

Local project data includes:

programs.json
welfare_programs.json
aid_and_support.json
assistance.json
dynamic_welfare.json
hospitals.json
universities.json
admin_data.json

The exact completeness and freshness of records depends on the current dataset.

For production use, a continuous verification and data-refresh process would be required.

Safety and Trust

KhidmatAI is designed as a welfare navigation and guidance system.

It should not claim:

Guaranteed eligibility
Guaranteed funding
Application approval
Guaranteed assistance

Instead, the system should communicate guidance using language such as:

“You may qualify”
“Potential match”
“Based on the available criteria”
“This requires verification”

Final eligibility and assistance decisions remain with the relevant organization.

Multilingual Experience

KhidmatAI is designed for multilingual interaction.

Supported language experience includes:

English
Urdu
Roman Urdu

The goal is to make welfare discovery easier for users who may not naturally communicate in formal English.

Nearby Support Architecture
User / City
     |
     v
Geolocation / City Resolution
     |
     v
OpenStreetMap / Overpass
     |
     +---- Hospitals
     +---- Clinics
     +---- Pharmacies
     +---- Welfare Centers
     +---- Community Centers
     +---- Universities
     +---- Colleges
     |
     v
Normalize + Deduplicate
     |
     v
Store in SQLite
     |
     v
Nearby Support Results
Running Locally
1. Clone the repository
git clone https://github.com/foziaali1122/KhidmatAI_Hackathon_Project.git
cd KhidmatAI_Hackathon_Project
2. Create virtual environment
python -m venv venv

Activate on Windows:

venv\Scripts\activate

Activate on Linux/macOS:

source venv/bin/activate
3. Install dependencies
pip install -r requirements.txt
4. Create .env

Copy:

.env.example

to:

.env

Add the required API keys/configuration.

Never commit real API keys to GitHub.

5. Run FastAPI

Because the FastAPI application is inside backend/main.py:

uvicorn backend.main:app --reload

Open:

http://127.0.0.1:8000

Swagger API documentation:

http://127.0.0.1:8000/docs
Environment Variables

Depending on the enabled services, the project can use variables such as:

GEMINI_API_KEY=
GEMINI_MODEL=

DASHSCOPE_API_KEY=
DASHSCOPE_BASE_URL=

GROQ_API_KEY=
GROQ_MODEL=

TAVILY_API_KEY=

Keep all secret keys inside .env.

Do not commit:

.env

to GitHub.

Deployment

The application can be deployed using a Python-compatible hosting platform.

The live prototype is currently hosted on Render:

https://khidmatai-hackathon-project.onrender.com/

Typical FastAPI start command:

uvicorn backend.main:app --host 0.0.0.0 --port $PORT

The deployment environment must provide the required environment variables for external AI/search services.

Product Roles
Citizen / User
Ask AI
Discover programs
Check eligibility
View sources
Find nearby support
Continue to next action
Organization
Manage organization information
Share support programs
Publish opportunities
Contribute welfare information
Admin
Manage programs
Manage organizations
Approve / review content
Manage facilities
Monitor platform activity
Maintain data quality
Design Philosophy

KhidmatAI is designed to be:

Human-first
Source-first
Action-oriented
Multilingual
Accessible
Trustworthy
Pakistan-focused

The interface is intentionally designed as a complete welfare navigation product rather than a generic AI chat interface.

Future Roadmap

Potential future development includes:

Larger verified welfare knowledge base
Automated data freshness checks
Stronger multilingual and Roman Urdu support
Better semantic retrieval evaluation
More advanced eligibility matching
Organization verification workflows
More complete location intelligence
User profiles and personalized recommendations
Notifications and reminders
Mobile application
Analytics and impact measurement
Stronger privacy and security controls
City-by-city expansion across Pakistan
Current Limitations

KhidmatAI is a hackathon-stage prototype.

Important limitations include:

Welfare data coverage is not exhaustive
Program information can change over time
External web/search services may become unavailable
AI responses depend on available context and model availability
Final eligibility decisions belong to the relevant organization
Some future workflows are planned rather than fully implemented

These limitations are intentionally acknowledged instead of presenting prototype functionality as a guaranteed production capability.

Hackathon

KhidmatAI is being developed for the:

Alibaba Cloud AI Hackathon Pakistan 2026

The project explores how AI, retrieval, multilingual interfaces, structured welfare data, web evidence, and location-aware discovery can be combined into a practical social-impact platform for Pakistan.

Team
Abdullah Jahangir

Team Member

Fozia Roshan

Team Member

Project Vision

“The right support should not depend on knowing where to look.”

KhidmatAI aims to make welfare support easier to find, understand, verify, and act on.

License

This project is currently a hackathon / prototype project.

See the repository for the latest project and deployment details.
