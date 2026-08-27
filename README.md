# AI-Powered IVR Assistant with Intelligent Escalation Logic 📞🤖

> *IEEE International Conference Publication (ISSF 2026)* | *Publication ID:* ISSF202637300  
> A production-grade, low-latency conversational Voice AI Agent designed to automate multi-lingual enterprise customer interactions with deterministic fallback state workflows.

---

## 🏗️ Architecture & System Topology

The system uses a decoupled, event-driven pattern designed to process real-time voice packets, evaluate prompt context via LLMs, and handle state tracking across modern cloud architectures:

text
 [Client Browser UI]  ──────────(Web Speech API)──────────> [Audio Buffer Intake]
 (Next.js / Tailwind)                                                │
                                                              (Speech-To-Text)
                                                                     ▼
[Supabase Storage] <──(Webhooks)── [Flask Backend Server] <── [Google Gemini 2.0]
 (Auth / Event Log)                 (Context Router)         (JSON Structured Output)


1. *Voice Streaming Interface:* Consumes real-time audio streams via the Web Speech API on the client interface to handle local Speech-to-Text (STT) tasks.
2. *Context Resolution Engine:* Routes raw text payloads to a Python Flask server, which orchestrates semantic assessment wrappers with the Google Gemini 2.0 Flash API.
3. *Deterministic Escalation Tier:* Detects consumer friction thresholds dynamically through structured JSON parameters, executing automated ticket creation processes.
4. *Persistent State Matrix:* Syncs user records, continuous transactional call history, and infrastructure ticket logs on a live Supabase backend.

---

## 🛠️ Technical Stack & Ecosystem

* *Frontend Client Interface:* Next.js, React, TypeScript, Tailwind CSS, HTML5 Web Speech API
* *Backend Runtime Environment:* Python, Flask Core REST APIs, Server-Sent Events (SSE)
* *Generative Intelligence Engine:* Google Gemini 2.0 Flash API (Structured System Prompts)
* *Cloud Infrastructure & Persistence:* Supabase Database Layers, Postman API Suites
* *Version Ecosystem:* Git, GitHub, Linux Deployment Frameworks

---

## 🚀 Key Architectural Breakthroughs

* *Real-Time Streaming Optimization:* Architected low-latency client-to-server data contracts using asynchronous execution models to guarantee fluid Speech-to-Text (STT) and Text-to-Speech (TTS) updates.
* *Deterministic Sentiment Escalation:* Devised intent-matching algorithms that evaluate conversation streams to verify if user needs surpass simple standard scripts, executing rapid ticketing actions via secure API webhooks.
* *Unified State Management:* Configured comprehensive relational database management systems using Supabase to manage user access protocols and session tokens without causing blocking issues.
* *Production Error-Handling Wrappers:* Implemented multi-layered safety catch filters across both the Flask endpoints and Next.js view models to ensure system reliability even during network disruptions.

---

## 📋 Directory Organization

text
├── frontend/               # Next.js customer application interface
│   ├── components/         # Reactive UI building blocks and microphone modules
│   └── pages/              # View components handling voice agent panels
├── backend/                # Flask engine core files
│   ├── app.py              # Main REST gateway and API controller
│   └── routes/             # Generative prompt mappings and pipeline routines
├── database/               # Supabase migration records and schema layouts
├── requirements.txt        # Backend dependencies and package requirements
└── README.md               # Architecture documentation


---

## 💻 Local Setup & Deployment Flow

### 1. Replicate Project Base
bash
git clone https://github.com
cd AI-IVR-Assistant


### 2. Configure Backend Pipeline
bash
cd backend
python -m venv venv
# Activate on Windows: venv\Scripts\activate | macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
python app.py


### 3. Bootstrap Client Framework
bash
cd ../frontend
npm install
npm run dev


---

## 🔮 Production Expansion Map
* [ ] *WebRTC Media Integration:* Upgrading the Web Speech API layers to native Twilio/WebRTC protocol structures to accept direct mobile phone trunk lines.
* [ ] *Vector Search Enrichment (RAG):* Connecting pgvector features into the Supabase database to allow the voice agent to answer highly complex company catalog questions.
* [ ] *Advanced Guardrail Arrays:* Implementing NeMo Guardrails to protect model inference channels against injection risks and unexpected toxic prompts.

---
💡 Authored and engineered under academic peer review by [Valleru Charan Tej](https://github.com).
