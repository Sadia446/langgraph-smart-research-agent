# Smart Research & Task Agent (LangGraph)
 
<p align="center">
<img src="https://img.shields.io/badge/Python-3.9+-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white"/>
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white"/>
<img src="https://img.shields.io/badge/Groq-F55036?style=for-the-badge&logoColor=white"/>
<img src="https://img.shields.io/badge/Tavily-4B5CFF?style=for-the-badge&logoColor=white"/>
<img src="https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white"/>
<img src="https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge"/>
</p>
 
<p align="center">
A tool-using conversational AI agent for <b>AI & EEG/BCI research</b> that searches the web, explains concepts, calculates, tracks time, and manages persistent research notes — built with <b>LangGraph, LangChain, Groq & Tavily</b>.
</p>
 
---
 
## Table of Contents
 
- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Setup & Installation](#setup--installation)
- [Configuration](#configuration)
- [How It Works](#how-it-works)
- [Agent Tools](#agent-tools)
- [Usage Examples](#usage-examples)
- [Roadmap](#roadmap)
- [Author](#author)
 
---
 
## Overview
 
**Smart Research & Task Agent** is a LangGraph-based AI assistant named **Nova**, designed for researchers working in **AI, EEG, and Brain-Computer Interfaces (BCI)**.
 
Instead of answering from model memory alone, Nova follows a **ReAct-style agent loop**: it decides which tool to call, executes it, reads the result, and only then responds. This keeps answers grounded in live sources, reproducible calculations, and persistent notes — with explicit rules against inventing facts.
 
The agent uses **six tools**, maintains **conversation memory** across turns via `MemorySaver`, and **streams** responses token-by-token.
 
---
 
## Features
 
| Feature | Description |
|:---|:---|
| Real-Time Search | Tavily search returns the latest news with source URLs |
| Background Knowledge | Wikipedia lookup for concepts and definitions |
| Safe Calculator | Multi-step math parsed with Python's `ast` module — no unrestricted `eval()` |
| Date & Time | Current date, day, time, and days left in the month for any IANA timezone |
| Persistent Notes | Save, list, search, and delete research notes stored in `notes_store.json` |
| Custom Domain Tool | `eeg_experiment_readiness_check` audits EEG/ML studies for reproducibility and leakage risks |
| Conversation Memory | Per-thread memory using LangGraph `MemorySaver` checkpointer |
| Streaming Output | Responses stream live to the console as they are generated |
| System Persona | "Nova" persona with explicit tool-usage rules and a no-hallucination policy |
| Atomic Note Writes | Notes are written through a temp file and replaced, preventing corrupted storage |
 
---
 
## Tech Stack
 
| Tool | Purpose |
|:---|:---|
| Python | Core language |
| LangGraph | Agent graph orchestration, state, and checkpointing |
| LangChain | Tool definitions, model initialization, and message handling |
| Groq (`openai/gpt-oss-120b`) | LLM inference backend (temperature 0) |
| Tavily Search | Real-time web search with source links |
| Wikipedia | Background knowledge retrieval |
| Google Colab | Notebook runtime and secrets management |
 
---
 
## Project Structure
 
```
Smart_Research_and_Task_Agent_LangGraph/
│
├── Smart_Research_and_Task_Agent_LangGraph.ipynb   # Complete agent notebook
├── notes_store.json                                # Auto-generated persistent notes
└── README.md                                       # Project documentation
```
 
**Notebook sections**
 
| # | Section | Purpose |
|:---|:---|:---|
| 1 | Install & API keys | Dependencies and secrets |
| 2 | State | `TypedDict` state with `add_messages` reducer |
| 3 | LLM | Groq model initialization |
| 4 | Tools | All six tools, bound to the LLM |
| 5 | System message | Nova's personality and tool rules |
| 6 | Graph | Agent ↔ tools loop with memory |
| 7 | Chat function | Streaming interface |
| 8–10 | Tests | Challenge scenario, tool tests, memory test |
| 11 | Interactive chat | Terminal-style conversation loop |
 
---
 
## Setup & Installation
 
**1. Clone the repository**
 
```bash
git clone https://github.com/Sadia446/smart-research-task-agent.git
cd smart-research-task-agent
```
 
**2. Create a virtual environment** (recommended, if running locally)
 
```bash
python -m venv venv
 
# On Windows:
venv\Scripts\activate
 
# On macOS/Linux:
source venv/bin/activate
```
 
**3. Install dependencies**
 
```bash
pip install -q langgraph langchain langchain-groq langchain-tavily langchain-community wikipedia
```
 
**4. Configure API keys**
 
Get a free key from [Groq](https://console.groq.com) and [Tavily](https://tavily.com), then set them as environment variables:
 
```bash
GROQ_API_KEY=your_groq_key
TAVILY_API_KEY=your_tavily_key
```
 
**5. Run the notebook**
 
Open the `.ipynb` file in Jupyter or Google Colab and run the cells top to bottom.
 
> **Google Colab:** add both keys under **Secrets** (🔑 icon) and enable notebook access. The notebook loads them with `userdata.get(...)`. If running locally, replace those lines with `os.environ[...]` assignments or a `.env` loader.
 
---
 
## Configuration
 
Core settings are defined directly in the notebook — no separate config file is required:
 
**Model**: `openai/gpt-oss-120b` via Groq, `temperature=0`
**Search Results**: Tavily `max_results=3`
**Wikipedia**: top 1 result, capped at 1,200 characters
**Default Timezone**: `Asia/Karachi`
**Notes Storage**: `notes_store.json` (local JSON file)
**Memory**: In-process `MemorySaver`, scoped by `thread_id`
 
---
 
## How It Works
 
The agent is a LangGraph state machine with a conditional tool loop:
 
```
START → agent → (tool call needed?) ─ yes → tools → agent → ... → END
                                     └─ no ────────────────────→ END
```
 
1. **State** — conversation messages are accumulated using the `add_messages` reducer.
2. **Agent node** — prepends Nova's system message and invokes the LLM with all six tools bound.
3. **Routing** — `tools_condition` checks whether the model requested a tool call.
4. **Tools node** — `ToolNode` executes the requested tools and returns results to the agent.
5. **Memory** — a `MemorySaver` checkpointer stores each conversation by `thread_id`, so separate threads stay isolated while follow-up questions keep context.
6. **Streaming** — `graph.stream(..., stream_mode="messages")` prints only the agent node's tokens as they arrive.
 
---
 
## Agent Tools
 
### Tool 1 — Tavily Search
Real-time web search for the latest news and developments. Nova always includes source URLs.
 
### Tool 2 — Wikipedia
Retrieves concise background knowledge for concepts and definitions.
 
### Tool 3 — Safe Calculator
Evaluates arithmetic by walking the parsed AST and allowing only whitelisted operations.
 
```python
calculator.invoke("sqrt(144) + 2**5")   # 44.0
calculator.invoke("(31 - 20) * 24")     # 264
```
 
Supports `+ - * / // % **`, unary signs, constants `pi` and `e`, and single-argument functions `sqrt, abs, round, log, log10, sin, cos, tan`. Anything else is rejected.
 
### Tool 4 — Date & Time
Returns date, weekday, time, days in the month, and days remaining until month-end for any IANA timezone (e.g. `Asia/Karachi`, `UTC`, `Europe/London`).
 
### Tool 5 — Notes Manager
Persistent CRUD notes stored in `notes_store.json`:
 
| Action | Description |
|:---|:---|
| `save` | Store a note with title, content, and UTC timestamp |
| `list` | Show all notes with a short preview |
| `search` | Find notes by keyword in title or content |
| `delete` | Remove a note by ID (e.g. `note_001`) |
 
### Tool 6 — EEG Experiment Readiness Check
A custom domain tool that audits an AI/EEG study against four criteria:
 
| Check | Requirement |
|:---|:---|
| Subject count | At least 10 subjects |
| Data split | Leakage-free train/val/test split |
| Evaluation | Multi-seed evaluation |
| Baseline | Strong baseline included |
 
Returns `READY` or `NEEDS_WORK` with the passed and missing checks.
 
---
 
## Usage Examples
 
**Multi-tool challenge (single conversation)**
 
```python
chat(
    "Search for the latest news in my field (brain-computer interfaces / EEG AI), "
    "explain the main concept using Wikipedia, calculate how many days are left until "
    "the end of this month in Asia/Karachi, and save a summary to my notes.",
    thread_id="challenge-1",
)
```
 
**Audit an EEG study**
 
```python
chat(
    "Audit my EEG experiment: 9 subjects, leakage-free split is True, "
    "multi-seed evaluation is True, strong baseline is True.",
    thread_id="test-custom",
)
# → Status: NEEDS_WORK (3/4) | Missing: Subject count >= 10
```
 
**Search saved notes**
 
```python
chat("Search my notes for 'EEG' or 'BCI' and list what you found.", thread_id="challenge-1")
```
 
**Conversation memory**
 
```python
chat("Hi, my name is Sadia and I am researching EEG motor imagery decoding.", thread_id="memory")
chat("What is my name and what am I researching?", thread_id="memory")
```
 
**Interactive mode**
 
```python
while True:
    user_input = input("You: ")
    if user_input.lower() == "exit":
        break
    print("Nova: ", end="")
    chat(user_input, thread_id="main")
```
 
---
 
## Roadmap
 
- [ ] Human-in-the-loop approval before deleting notes (`interrupt` + resume)
- [ ] Persistent checkpointer (SQLite/Postgres) so memory survives restarts
- [ ] Unique note IDs that stay stable after deletions
- [ ] Streamlit or Gradio chat interface
- [ ] Paper search tool (arXiv / Semantic Scholar) for EEG/BCI literature
- [ ] Extend the readiness check with cross-subject validation and artifact-rejection checks
 
---
 
## Author
 
**Sadia Noreen**
*Software Engineering Graduate | AI & ML Enthusiast*
 
---
 
