# MediMind — AI-Powered Healthcare Assistant

## Live Demo

**Deployed Application:** https://medi-mind-r1rqd4dv6-dharanis-projects-5f443230.vercel.app


MediMind is an AI-assisted healthcare application designed to help users explore health information and understand medical documents through a conversational interface.

> **Important:** MediMind is an informational support tool, not a substitute for a qualified healthcare professional. AI-generated responses may be incomplete or incorrect. Do not use the application for emergency decisions or self-diagnosis.

## Overview

MediMind brings together a web interface and an AI-enabled backend to support healthcare-related question answering. The project uses a retrieval-augmented generation (RAG) approach to ground responses in available reference documents.

## Key Capabilities

- Conversational interaction for healthcare-related questions.
- Retrieval of relevant information from an indexed document collection.
- AI-generated responses based on retrieved context.
- A web frontend connected to a Python API backend.

*Only describe features as available in the deployed version; capabilities may depend on configured services and API keys.*

## Technology Stack

- **Frontend:** React, Vite
- **Backend:** Python, FastAPI
- **AI orchestration:** LangGraph
- **LLM provider:** Groq
- **Architecture:** Retrieval-Augmented Generation (RAG)

## High-Level Workflow

1. A user submits a healthcare-related question through the frontend.
2. The frontend sends the request to the backend API.
3. The backend processes the query and retrieves relevant reference content.
4. The AI workflow uses the retrieved context to prepare a response.
5. The response is returned to the frontend for display.

## Getting Started

### Prerequisites

- Python 3.10 or later
- Node.js and npm
- Git
- Required API credentials for the AI services used by your local configuration

### Clone the repository

```bash
git clone https://github.com/dharanivavilla28/medimind.git
cd medimind
```

### Backend setup

Open a terminal in the backend directory that contains `requirements.txt`:

```bash
python -m venv venv
```

Activate the environment:

**Windows**
```bash
venv\Scripts\activate
```

**macOS / Linux**
```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create the environment file required by your backend (for example, `.env`) and add the API keys and configuration values referenced by the code. Never commit real API keys.

Start the API using the actual FastAPI import path in your project. For example, if the application object is `app` in `backend/api.py`:

```bash
uvicorn backend.api:app --reload
```

If your entry-point differs, replace the import path with the one used in your repository.

### Frontend setup

Open another terminal in the frontend directory containing `package.json`:

```bash
npm install
npm run dev
```

Open the local URL printed by Vite in the terminal.

## Environment Variables

Add only the variables that your code actually reads. Typical examples for an AI-backed application may include an LLM API key and a backend URL for the frontend. Keep secrets in local environment files and configure production secrets through your hosting provider.

## Demo Patient Document

A fictional sample patient document is provided separately as `dummy_patient_record.pdf`. It contains synthetic data for demonstration and testing only. It does not describe a real person and must not be used to make clinical decisions.

## Deployment

Deploy the backend and frontend as separate services if that matches your project configuration. Configure the frontend's API base URL to point to the deployed backend, allow the deployed frontend origin in the backend's CORS settings, and add required secrets in the hosting provider's environment settings.

## Repository

[GitHub — dharanivavilla28/medimind](https://github.com/dharanivavilla28/medimind)

## Disclaimer

MediMind is an educational/software project. It does not provide a medical diagnosis, prescribe treatment, or replace professional medical advice. Always consult a licensed healthcare professional for medical concerns. In an emergency, contact local emergency services.
