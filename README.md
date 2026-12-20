# Azure Foundry IT Support Agent

An IT support AI agent built with **Microsoft Azure AI Foundry** and the Python SDK (`AIProjectClient`). It combines managed cloud agents with native tools (**File Search** and **Code Interpreter**) to answer IT policy questions and analyze system performance logs.

## Architecture & Workflow
User (CLI) → AIProjectClient (InteractiveBrowserCredential) → Microsoft Foundry Agent
├── File Search (IT_Policy.txt)
└── Code Interpreter (system_performance.csv)

- **Authentication:** Uses `InteractiveBrowserCredential` via Azure Identity (no hardcoded API keys).
- **Knowledge & Analysis:**
  - `IT_Policy.txt` — Internal IT policy document queried via File Search.
  - `system_performance.csv` — System metrics analyzed dynamically via Code Interpreter.
- **Validation:** Tested against both **use cases** (standard policy lookups and CPU/memory analysis) and **edge cases** (missing/ambiguous inputs and out-of-scope requests).

## Project Structure
azure-foundry-it-support-agent/
├── Python/
│   ├── agent_with_functions.py
│   └── requirements.txt
├── IT_Policy.txt
├── system_performance.csv
└── .gitignore

## Setup & Usage

1. **Create a virtual environment and install dependencies:**
   ```bash
   python3 -m venv labenv
   source labenv/bin/activate
   pip install -r Python/requirements.txt

1. Configure environment variables:
Create a .env file inside Python/ with your Microsoft Foundry project endpoint:

Fragmento de código
PROJECT_ENDPOINT=https://<your-resource>[.services.ai.azure.com/api/projects/](https://.services.ai.azure.com/api/projects/)<your-project>
AGENT_NAME=it-support-agent

2.Run the agent:
python3 Python/agent_with_functions.py

