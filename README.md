# 📊 Stock Picker - Multi-Agent Investment Research System

A hierarchical multi-agent AI system built with CrewAI that discovers trending companies, performs financial research, and recommends investment opportunities with push notifications.

![CrewAI](https://img.shields.io/badge/CrewAI-000000?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white)

## ✨ Features

- **4-Agent Hierarchical System**: Manager coordinates Finder, Researcher, and Picker agents
- **Structured Outputs**: Pydantic-validated JSON schemas for reliable data flow
- **Multi-Modal Memory**: Long-term (SQLite) + Short-term (RAG) + Entity memory to prevent duplicates
- **Web Research Tools**: SerperDevTool integration for real-time financial news and data
- **Push Notifications**: Automated alerts for investment recommendations
- **Persistent Context**: Memory system tracks previously analyzed companies across sessions

## 🏗️ Architecture

The system uses a **CrewAI hierarchical framework** with four specialized agents:

- **Manager Agent** (GPT-4o)
  - Orchestrates task delegation across specialist agents
  - Ensures workflow completion and quality control

- **Trending Company Finder Agent**
  - Scans latest financial news in specified sector
  - Identifies 2-3 trending companies using SerperDevTool
  - Uses memory to avoid duplicate discoveries

- **Financial Researcher Agent**
  - Performs deep analysis on trending companies
  - Evaluates market position, outlook, and investment potential
  - Generates structured research reports

- **Stock Picker Agent**
  - Synthesizes research findings
  - Selects best investment opportunity
  - Sends push notification and detailed decision report

## 📋 Prerequisites

- Python >=3.10 <3.13
- [UV](https://docs.astral.sh/uv/) package manager
- API keys required

## 🛠️ Installation

1. Install UV:
```bash
pip install uv
```

2. Install dependencies:
```bash
crewai install
```

3. Create a `.env` file in the project root:
```env
OPENAI_API_KEY=your_key_here
SERPER_API_KEY=your_key_here
PUSHOVER_TOKEN=your_token_here
PUSHOVER_USER=your_user_here
```

## 🎯 Usage

Run from project root:
```bash
crewai run
```

The default sector is set in `src/stock_picker/main.py` (e.g., "Technology").

## ⚙️ Configuration

- **Agents**: `src/stock_picker/config/agents.yaml`
- **Tasks**: `src/stock_picker/config/tasks.yaml`
- **Sector input**: Edit `src/stock_picker/main.py`
- **Crew workflow**: `src/stock_picker/crew.py`
- **Memory storage**: `./memory/` directory

## 📁 Project Structure

```text
stock_picker/
├── src/stock_picker/
│   ├── main.py
│   ├── crew.py
│   ├── config/
│   │   ├── agents.yaml
│   │   └── tasks.yaml
│   └── tools/
│       └── push_tool.py
├── memory/
│   └── long_term_memory_storage.db
├── output/
├── knowledge/
└── pyproject.toml
```

## 📤 Output

The system generates three output files:

- `output/trending_companies.json` - List of trending companies (Pydantic validated)
- `output/research_report.json` - Detailed research analysis (Pydantic validated)
- `output/decision.md` - Final investment recommendation with rationale

## 🧠 Memory System

- **Long-Term Memory**: SQLite database persists company analysis history
- **Short-Term Memory**: RAG-based storage for current session context
- **Entity Memory**: Tracks key information about companies and prevents duplicates

## 🛠️ Technologies

CrewAI, Python, Pydantic, OpenAI GPT-4o/GPT-4o-mini, SerperDevTool, RAG Memory, SQLite
