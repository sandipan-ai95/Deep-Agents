# Agents Guide — Market Research Deep Agent

This document tells AI coding agents (Claude Code, Cursor, Copilot, etc.) how to work
effectively inside this project.

## Project Overview

A `deepagents`-based **market research assistant** that gathers information about:
- Market trends
- Customer preferences
- Competitive analysis
- Emerging technologies (focus: networking & AI networking)

The agent is designed to use **sub-agents for parallel research** and synthesize findings
into concise, cited summaries.

## Tech Stack

| Layer | Choice |
|---|---|
| Language | Python 3.13 |
| Agent framework | `deepagents` |
| Orchestration | LangGraph, LangChain |
| LLM | OpenAI `gpt-4o-mini` (default), `gpt-4o` for higher quality |
| Web search | Tavily |
| Env management | `python-dotenv` |
| Notebooks | Jupyter in VS Code |

## Folder Layout

```
Deep Agents/
├── backend.ipynb              # Backend experiments (State/Filesystem/Store/Composite)
├── contextengineering.ipynb   # Active file — market research agent demo
├── reports/                   # Output folder for FilesystemBackend
└── projectas/
    └── agents.md              # ← this file
```

## Setup

```bash
cd /Users/sandidas/Documents/Agentic_AI
source venv/bin/activate
pip install --upgrade deepagents langgraph langchain langchain-openai \
                       tavily-python python-dotenv
```

Environment variables (in `/Users/sandidas/Documents/Agentic_AI/.env`):

```env
OPENAI_API_KEY=sk-...
GROQ_API_KEY=gsk_...
TAVILY_API_KEY=tvly-...
```

## Core Pattern — Minimal Working Agent

The current `contextengineering.ipynb` cell has **two issues**:
1. ❌ No `tools=[]` — agent has nothing to research with → infinite loop
2. ❌ Mentions "sub-agents" in the prompt but none are configured

**Correct shape:**

```python
import os
from typing import Literal
from tavily import TavilyClient
from deepagents import create_deep_agent

tavily = TavilyClient(api_key=os.getenv("TAVILY_API_KEY"))

def web_search(query: str,
               max_results: int = 5,
               topic: Literal["general", "news"] = "general"):
    """Search the web with Tavily for up-to-date information."""
    return tavily.search(query=query, max_results=max_results, topic=topic)

agent = create_deep_agent(
    model="openai:gpt-4o-mini",
    tools=[web_search],                       
    system_prompt=(
        "You are a market research assistant. "
        "Use web_search to gather evidence on trends, customers, and competitors. "
        "Always cite source URLs. Keep final reports concise (<600 words) and actionable."
    ),
)

result = agent.invoke(
    {"messages": [{"role": "user", "content": "..."}]},
    config={"recursion_limit": 60},           
)

print(result["messages"][-1].content)        
```

## Adding Sub-Agents for Parallel Research

If you want true parallel research (matches the system prompt's intent):

```python
agent = create_deep_agent(
    model="openai:gpt-4o-mini",
    tools=[web_search],
    subagents=[
        {
            "name": "trend_researcher",
            "description": "Researches ONE market trend in depth and returns a cited summary.",
            "prompt": (
                "Use web_search to investigate ONE specific trend. "
                "Return a 150-word summary with 3+ source URLs."
            ),
            "tools": ["web_search"],
        },
        {
            "name": "competitor_researcher",
            "description": "Researches ONE company's strengths, weaknesses, and market position.",
            "prompt": (
                "Use web_search to profile ONE company. "
                "Return: market position, 3 strengths, 3 weaknesses, source URLs."
            ),
            "tools": ["web_search"],
        },
        {
            "name": "tech_researcher",
            "description": "Researches ONE emerging technology and its adoption signals.",
            "prompt": (
                "Use web_search to investigate ONE emerging technology. "
                "Return: definition, key vendors, adoption signals, source URLs."
            ),
            "tools": ["web_search"],
        },
    ],
    system_prompt=(
        "You are a market research lead. "
        "Delegate research to sub-agents IN PARALLEL using the `task` tool: "
        "one trend per trend_researcher call, one company per competitor_researcher call, "
        "one technology per tech_researcher call. "
        "Then synthesize their summaries into a single concise report (<800 words) with citations."
    ),
)
```

## Conventions

###  Always do
- Use **real model names**: `openai:gpt-4o-mini`, `openai:gpt-4o`, `openai:gpt-5-mini`.
- Pass `config={"recursion_limit": 60}` (or higher for sub-agent workflows).
- Give agents **real `tools=[...]`** matching what the prompt asks them to do.
- Print `result["messages"][-1].content`, not the whole `result`.
- Use `agent.stream(...)` instead of `.invoke(...)` for long tasks to see progress.
- Save reports to disk via `FilesystemBackend(root_dir="reports")` when output matters.

### ❌ Never do
- ❌ Mention tools/sub-agents in the prompt without configuring them.
- ❌ Commit `.env` or `reports/` to git.
- ❌ Return `result` directly in notebooks — it dumps massive state and freezes the UI.
- ❌ Use `StateBackend` and expect files on disk — only `FilesystemBackend` does that.

## Debugging Checklist

If the agent **hangs** or runs for many minutes:

| Symptom | Cause | Fix |
|---|---|---|
| Stuck >2 min, no output | No `tools` + prompt asks for research | Add `tools=[web_search]` |
| `recursion_limit` error | Sub-agents bouncing | Raise to 100, narrow scope |
| `model not found` | Fake model name | Use `gpt-4o-mini` |
| Empty `result["files"]` | Using `StateBackend` but expecting disk | Switch to `FilesystemBackend` |
| Network/SSL errors | Corporate proxy | Install `pip-system-certs` |

## Useful Snippets

### Stream progress (recommended for long tasks)
```python
for chunk in agent.stream(
    {"messages": [{"role": "user", "content": "..."}]},
    config={"recursion_limit": 60},
    stream_mode="updates",
):
    for node, update in chunk.items():
        print(f"\n--- {node} ---")
        for m in update.get("messages", []):
            if getattr(m, "content", ""):
                print(m.content[:300])
```

### Save final report to disk
```python
from pathlib import Path
out = Path("/Users/sandidas/Documents/Agentic_AI/Deep Agents/reports/market_report.md")
out.parent.mkdir(parents=True, exist_ok=True)
out.write_text(result["messages"][-1].content, encoding="utf-8")
print(f" Saved to {out}")
```

### List models available to your API key
```python
from openai import OpenAI
client = OpenAI()
for m in sorted(m.id for m in client.models.list().data if "gpt" in m.id):
    print(m)
```

## References

- deepagents: https://github.com/langchain-ai/deepagents
- LangGraph: https://langchain-ai.github.io/langgraph/
- Tavily: https://docs.tavily.com/
- AGENTS.md spec: https://agents.md