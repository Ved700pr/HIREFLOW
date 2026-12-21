# HIREFLOW

HIREFLOW is a multi-agent recruitment screening and interview scheduling pipeline built with Microsoft Semantic Kernel (Python).

Given a job description and a folder of resumes, the pipeline:

- Extracts structured candidate profiles
- Scores candidates against the role requirements
- Produces a ranked shortlist and evidence-based rationale
- Checks rationales for protected-attribute bias
- Selects the top candidates and assigns available interview slots

The project also provides a Streamlit web interface and a command-line runner.

## Project layout

```text
hireflow/
├── app.py                  Streamlit frontend
├── main.py                 Command-line runner
├── hireflow/               Agent, tool, and shared-state implementation
├── data/                   Sample job description, resumes, and availability
├── docs/                   Architecture documentation and diagram
├── notebooks/              Demo notebook
├── tests/                  Unit and frontend tests
└── requirements*.txt       Runtime and development dependencies
```

## Requirements

- Python 3.10–3.13
- Internet access for the first dependency installation
- No API key is required for normal pipeline operation

## Setup

### Linux / macOS / Git Bash

```bash
cd hireflow
./setup.sh
```

Add `dev` to install the test and notebook dependencies:

```bash
./setup.sh dev
```

### Windows

```powershell
cd hireflow
.\setup.bat
```

Add `dev` for optional development dependencies:

```powershell
.\setup.bat dev
```

For a manual setup, activate a Python virtual environment and install:

```bash
cd hireflow
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

On Windows, activate the environment with:

```powershell
.venv\Scripts\activate
```

## Run

Activate the virtual environment, then run from the `hireflow/` directory:

```bash
# Streamlit web app
streamlit run app.py

# Command-line pipeline
python main.py

# Tests
pytest -q
```

## Optional AI providers

HIREFLOW uses deterministic Python logic for parsing, scoring, ranking, scheduling, and decisions. AI providers only polish short rationales. If no provider is configured, the pipeline uses a fact-based template and continues without an API key.

Copy `hireflow/.env.example` to `hireflow/.env` and optionally set `GEMINI_API_KEY`, `GROQ_API_KEY`, or `OLLAMA_ENABLED=1`.

Set `HIREFLOW_LLM=off` to disable model calls entirely.

## Documentation

The existing project README contains detailed architecture, scoring, setup, troubleshooting, and output information:

- [`hireflow/README.md`](hireflow/README.md)
- [`Architecture`](hireflow/docs/architecture.md)
