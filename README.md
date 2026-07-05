# MCP Autonomous Trading Floor: Multi-Agent Financial Orchestration

[![Python 3.12](https://img.shields.io/badge/python-3.12-blue.svg)](https://www.python.org/downloads/release/python-3120/)
[![Framework: OpenAI Agents](https://img.shields.io/badge/Framework-OpenAI%20Agents-orange)](https://platform.openai.com/docs/assistants/overview)
[![Standard: MCP](https://img.shields.io/badge/Standard-Model%20Context%20Protocol-green)](https://modelcontextprotocol.io/)
[![Frontend: React & Vite](https://img.shields.io/badge/Frontend-React%20%7C%20Vite-blue)](https://vitejs.dev/)

A robust, full-stack, multi-agent trading simulation environment powered by the **Model Context Protocol (MCP)**. This system deploys a trading floor of four autonomous AI personas (simulating legendary investors like Warren Buffett and George Soros). Each agent autonomously researches market trends, evaluates portfolio risk, evolves its own trading strategy, and executes simulated trades in real-time.

> **Note for Recruiters/Tech Leads:** This project demonstrates advanced capabilities in **Full-Stack AI Engineering**. It showcases hybrid orchestration (Python code + LLM Agent-as-a-tool), seamless integration of 6 different MCP servers (providing 17+ tools), custom tracing for observability (SQLite-based logging), and a decoupled modern architecture (FastAPI backend + React/TypeScript frontend).

---

## Live Trading Dashboard (System UI)

![Trading Floor Dashboard](assets/UI_React.png)
*Figure: The React-based production frontend displaying real-time agent observability, portfolio heatmaps, and simulated profit generation.*

---

## System Architecture & Technical Highlights

This project moves beyond standard chatbot implementations to demonstrate a fully decoupled, production-ready AI orchestration system.

1. **Standardized Tooling via MCP:**
   Instead of writing brittle, hardcoded API integrations, this system utilizes the Model Context Protocol to equip agents with dynamic capabilities:
   - **Market Data MCP:** Connects to the Massive API (Polygon) for live stock/ETF pricing.
   - **Tavily & Fetch MCP:** Empowers the agents to browse the web and scrape real-time financial news.
   - **Memory MCP (LibSQL):** Provides dedicated, isolated long-term vector memory for each trader to prevent data leakage and strategy homogenization.
   - **Pushover MCP:** Sends critical execution alerts directly to the user's mobile device.

2. **Hybrid Multi-Agent Orchestration:**
   - **Code-driven Loop:** A robust Python `asyncio` loop manages the core trading cycles, guaranteeing system stability and predictable execution intervals.
   - **LLM-driven Autonomy (Agent-as-a-Tool):** Trader agents (decision-makers) are dynamically equipped with a subordinate "Researcher Agent". The Trader autonomously decides *when* to invoke the Researcher to dive deep into a specific asset.

3. **Custom Observability Pipeline:**
   The default OpenAI SDK traces were overridden using a custom `TracingProcessor`. Every token generated, tool called, and logic span is captured and routed to a local SQLite database, allowing the React frontend to stream the agents' "thoughts" in real-time.

---

## The Trading Floor (Agent Personas)

To evaluate financial logic consistency across identical models, the system runs 4 distinct agent personas concurrently using **GPT 5.4 mini**, each equipped with isolated memory files and unique investment strategies:

| Persona | Baseline Strategy | Underlying Model | Current Simulated Performance |
| :--- | :--- | :--- | :---: |
| **Warren** | Value-oriented, long-term wealth creation. | GPT 5.4 mini | **+$1,005** 📈 |
| **George** | Aggressive macro trader, exploiting market mispricings. | GPT 5.4 mini | **-$2,775** 📉 |
| **Ray** | Systematic, principles-based approach using macro insights. | GPT 5.4 mini | **+$18** 📈 |
| **Cathie** | Disruptive innovation, focusing heavily on Crypto ETFs. | GPT 5.4 mini | **$0** ➖ |

*(Note: ROI metrics reflect real-time adaptive strategies in response to dynamic market conditions. This performance table represents a current snapshot and will be periodically updated in the future to track long-term ROI and determine the ultimate winning strategy! This software is strictly for educational and architectural demonstration, not for actual financial trading).*

---

## Project Structure

```text
trading_floor/
├── backend/                  # Core AI logic and API layer
│   ├── api.py                # FastAPI endpoints serving agent data and traces
│   ├── traders.py            # Agent orchestration, personas, and Agent-as-a-Tool logic
│   ├── mcpservers.py         # MCP server initialization and dynamic parameter injection
│   ├── tradingfloor.py       # The asyncio orchestration loop (cron-like execution)
│   ├── traces.py             # Custom OpenAI TracingProcessor for SQLite logging
│   ├── market.py             # Massive API interactions and simulated failovers
│   ├── templates.py          # Centralized prompt templates for the trading ecosystem
│   └── reset.py              # Database seeding for fresh agent environments
├── frontend/                 # Modern UI built with React, TypeScript, and Vite
│   ├── src/                  # Component logic for the Trading Dashboard
│   ├── index.html            # Frontend application entry point
│   ├── package.json          # Node dependencies
│   └── vite.config.ts        # Vite configuration
├── demo/                     # Prototyping UI
│   ├── app.py                # Gradio dashboard launcher
│   └── util.py               # UI utility functions and theme management
├── memory/                   # SQLite databases storing individual agent long-term memory
│   ├── Warren.db             # Isolated state for Warren Buffett persona
│   ├── George.db             # Isolated state for George Soros persona
│   ├── Ray.db                # Isolated state for Ray Dalio persona
│   └── Cathie.db             # Isolated state for Cathie Wood persona
├── accounts.db               # Global source of truth for balances, positions, and history
├── app.py                    # Gateway script for the core platform application
├── .env.example              # Template for required API keys (OpenAI, Massive, etc.)
├── pyproject.toml            # Project dependency and environment configuration
└── uv.lock                   # Deterministic lockfile for exact Python reproducibility
```
---
## Quick Start (Reproducibility)

The project requires both a Python environment (managed by `uv`) and a Node environment (managed by `npm`).

### 1. Prerequisites
- [uv](https://github.com/astral-sh/uv) (Python package manager).
- Node.js & npm (for the React frontend).
- API Keys: OpenAI, Massive (Polygon), Tavily, and Pushover.

### 2. Environment Setup
Clone the repository and install the backend dependencies:
```bash
uv sync
```
Set up your environment variables:

```bash
cp .env.example .env
# Edit .env and inject your specific API keys
```

### 3. Initialize the Frontend
Navigate to the frontend directory and install the required Node packages:
```bash
cd frontend
npm install
cd ..
```

### 4. Launch the System (3 Terminals Required)
Terminal 1: Start the Backend API (FastAPI)

```Bash
uv run uvicorn backend.api:app --port 8000
```
Terminal 2: Start the React Dashboard

```Bash
cd frontend
npm run dev
```
Terminal 3: Ignite the Trading Floor
Kick off the autonomous trading loop. The agents will wake up, evaluate the market, and begin trading.

```Bash
uv run -m backend.tradingfloor
```

-----Architected by Hung Tong-----