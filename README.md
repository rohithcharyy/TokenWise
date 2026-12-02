# TokenWise
### AI Context Optimization & Multi-LLM Integration Platform

TokenWise is an AI-powered platform designed to make interactions with Large Language Models (LLMs) more efficient and reliable through context optimization and multi-model integration.

The platform aims to reduce unnecessary context, improve token efficiency, and provide a unified interface for interacting with multiple AI models. It also incorporates a fallback-oriented architecture to help maintain continuity when a configured model becomes unavailable.

---

## Overview

Working with AI models often involves sending lengthy prompts and conversation histories. Repeated or irrelevant information can increase token consumption, potentially resulting in higher API costs and inefficient use of available context windows.

Additionally, depending on a single AI provider can create reliability issues when the provider experiences rate limits, temporary outages, or API failures.

TokenWise addresses these challenges through two central ideas:

- **Context Optimization:** Process input context to reduce unnecessary or redundant information while retaining important information.
- **Multi-LLM Integration:** Provide a centralized platform for interacting with multiple configured language models, with a fallback mechanism designed to handle eligible provider failures.

The project combines a React-based frontend with a Python and FastAPI backend to provide an accessible interface for AI interaction and context management.

---

## Key Features

### 1. Context Optimization
- Process input context before sending it to an AI model.
- Identify and reduce unnecessary or redundant information using the implemented optimization logic.
- Aim to preserve important instructions and relevant context.
- Support token-usage comparison where implemented.

### 2. Multi-LLM Integration
- Integrate multiple configured AI model providers.
- Provide a centralized interface for model interaction.
- Support model selection through the application's configuration and integration logic.
- Maintain a modular foundation for adding more providers.

### 3. Fallback Mechanism
- Designed to handle eligible model-provider failures.
- Allows an alternative configured model to be attempted when fallback conditions are met.
- Aims to improve the reliability and continuity of AI interactions.

### 4. AI Workspace
- Provides an interface for submitting prompts and interacting with AI models.
- Displays generated responses.
- Brings AI interaction and available optimization functionality into one workspace.

### 5. Dashboard
- Provides a centralized overview of available application information.
- Organizes access to the platform's main features.

### 6. Analysis
- Provides an interface for examining available context and optimization information.
- Helps users understand token usage and optimization outcomes where supported.

### 7. Settings
- Provides configuration options for supported application preferences.
- Supports applicable model and workspace settings.

---

## System Architecture

TokenWise follows a frontend-backend architecture with separate components for context processing and AI model integration.

```text
                 ┌──────────────────────┐
                 │         User         │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │   React + Vite UI    │
                 │                      │
                 │  Dashboard           │
                 │  AI Workspace        │
                 │  Analysis            │
                 │  Settings            │
                 └──────────┬───────────┘
                            │
                       HTTP Requests
                            │
                            ▼
                 ┌──────────────────────┐
                 │   FastAPI Backend    │
                 │                      │
                 │  API Processing      │
                 │  Request Handling    │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │ Context Optimization │
                 │                      │
                 │ Context Processing   │
                 │ Redundancy Reduction│
                 │ Token Analysis       │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │  LLM Integration     │
                 │                      │
                 │  Model Selection     │
                 │  Provider Handling   │
                 └──────────┬───────────┘
                            │
                 ┌──────────┴───────────┐
                 ▼                      ▼
          ┌──────────────┐       ┌──────────────┐
          │ Primary LLM  │       │ Fallback LLM │
          │   Provider   │       │   Provider   │
          └──────┬───────┘       └──────┬───────┘
                 │                      │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │   Backend Response   │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │   Frontend Display   │
                 └──────────────────────┘
```

*Note: The diagram represents the intended logical architecture. Individual components and fallback paths should be considered implemented only to the extent supported by the current codebase.*

---

## Technology Stack

| Category | Technology | Purpose |
|---|---|---|
| Frontend | React | Building the user interface |
| Frontend Tooling | Vite | Development server and build tooling |
| Styling | CSS | Interface styling and layout |
| Backend | Python | Backend application logic |
| Backend Framework | FastAPI | API development and request handling |
| AI Integration | Configured LLM APIs | Language-model interaction |
| Data Storage | Browser localStorage | Applicable local user preferences |
| Version Control | Git | Source-code version management |
| Repository Hosting | GitHub | Project hosting and collaboration |
| IDE | Visual Studio Code | Development environment |

---

## Project Structure

The project is organized into separate frontend and backend directories.

```text
TokenWise/
│
├── backend/
│   ├── .venv/
│   ├── main.py
│   ├── requirements.txt
│   ├── .env
│   └── ...
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   │   └── layout/
│   │   │       └── Sidebar.jsx
│   │   ├── pages/
│   │   │   ├── AI.jsx
│   │   │   └── Settings.jsx
│   │   ├── App.jsx
│   │   ├── App.css
│   │   └── ...
│   ├── package.json
│   └── ...
│
├── .gitignore
└── README.md
```

*The structure above is illustrative. Actual filenames and directories may differ depending on the current implementation.*

---

## Installation and Setup

Follow these steps to run TokenWise locally.

### Prerequisites

Make sure the following software is installed:

- Python 3.10 or later (use the version supported by the backend dependencies).
- Node.js and npm.
- Git.
- Visual Studio Code or another code editor.

### 1. Clone the Repository

```bash
git clone https://github.com/rohithcharyy/TokenWise.git
```

Navigate into the project directory:

```bash
cd TokenWise
```

### 2. Backend Setup

Navigate to the backend directory:

```powershell
cd backend
```

Create a virtual environment if one does not already exist:

```powershell
python -m venv .venv
```

Activate the virtual environment in PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install the required Python dependencies:

```powershell
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file inside the backend directory.

Add the API credentials required by the providers configured in your backend.

Example:

```env
OPENAI_API_KEY=your_openai_api_key
GROQ_API_KEY=your_groq_api_key
GEMINI_API_KEY=your_gemini_api_key
OPENROUTER_API_KEY=your_openrouter_api_key
```

Only configure the providers and variable names actually supported by the current backend implementation.

**Security note:** Never commit API keys or other secrets to GitHub. Keep `.env` in `.gitignore`.

### 4. Start the Backend Server

From the backend directory, run:

```powershell
uvicorn main:app --reload
```

If your FastAPI application uses a different module path, replace `main:app` with the correct application import path.

The backend will typically be available at:

```text
http://127.0.0.1:8000
```

FastAPI interactive API documentation, when enabled:

```text
http://127.0.0.1:8000/docs
```

### 5. Frontend Setup

Open a second terminal and navigate to the frontend directory:

```powershell
cd frontend
```

Install the frontend dependencies:

```powershell
npm install
```

Start the development server:

```powershell
npm run dev
```

Vite will display the local frontend address in the terminal, typically:

```text
http://localhost:5173
```

Open the displayed address in your browser to access TokenWise.

---

## Application Workflow

A typical AI interaction follows this sequence:

1. The user enters a prompt through the AI Workspace.
2. The frontend sends the request to the backend.
3. The backend processes and validates the request.
4. The context optimization component processes the available context, if enabled.
5. The model integration component prepares the request for the selected provider.
6. The configured AI provider processes the request.
7. If an eligible provider failure occurs and fallback is configured, the application can attempt an alternative model.
8. The backend returns the response to the frontend.
9. The interface displays the generated response and available optimization information.

---

## Multi-LLM Integration and Fallback

Supporting multiple language models provides flexibility when working with different AI providers.

Different models may offer different capabilities, context limits, response speeds, pricing, and availability.

TokenWise is designed around a modular integration approach that can support multiple configured providers.

### Fallback Workflow

```text
       User Request
            |
            v
      Primary Model
            |
            v
      Request Status
            |
       +----+----+
       |         |
     Success   Failure
       |         |
       v         v
    Return    Check Fallback
    Response  Configuration
                  |
             +----+----+
             |         |
          Available  Unavailable
             |         |
             v         v
        Alternative  Return
           Model      Error
             |
             v
        Return Response
```

Fallback should be attempted only for eligible failures. It cannot guarantee successful processing if all configured providers are unavailable or the request itself is invalid.

---

## Expected Outcomes

TokenWise aims to provide:

- More efficient handling of AI context.
- Reduced unnecessary context through optimization.
- Better visibility into token usage where measurement is supported.
- A centralized interface for interacting with multiple AI models.
- Improved resilience through configured fallback mechanisms.
- A modular foundation for future AI integration and optimization improvements.

Actual performance improvements should be established through testing and measured results rather than assumed.

---

## Future Scope

Potential future enhancements include:

- Integration with additional LLM providers.
- More advanced context compression techniques.
- Improved preservation of important information during optimization.
- Detailed token-consumption and API-cost analytics.
- Intelligent model routing based on cost, latency, context limits, and availability.
- More comprehensive provider health checks and fallback strategies.
- Automated testing and benchmarking of optimization quality.
- User-configurable optimization strategies.

---

## Security Considerations

- API keys should be stored in environment variables and never exposed in frontend code.
- The `.env` file should not be committed to the repository.
- Provider errors should be handled without exposing sensitive credentials.
- Requests and responses should be validated appropriately.
- Fallback requests should use bounded retries to avoid unnecessary API consumption.
- User data and conversation context should be handled carefully.

---

## Contributing

Contributions and suggestions are welcome.

To contribute:

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Test the changes locally.
5. Submit a pull request describing the improvements.

---

## Author

**Rohith Chary**

Project: **TokenWise**  
Category: AI / Full-Stack Development  
Repository: https://github.com/rohithcharyy/TokenWise

---

## License

This project is currently an academic development project. A formal open-source license can be added when the repository's licensing terms are finalized.