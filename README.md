# UdaPlay – AI Research Agent for Video Games

UdaPlay is an AI research assistant that answers natural language questions about video games using a two-tier system: **RAG over a local game dataset** first, then **Tavily web search** when needed.

## Features

- **RAG pipeline**: ChromaDB + OpenAI embeddings over a JSON game dataset
- **Agent tools**: `retrieve_game`, `evaluate_retrieval`, `game_web_search`
- **Evaluation**: Black box, single-step, and trajectory evaluation over test cases
- **Reporting**: Structured answers with optional source citations

## Setup

1. **Environment**

   ```bash
   python -m venv .venv
   source .venv/bin/activate   # or .venv\Scripts\activate on Windows
   pip install -r requirements.txt
   ```

2. **API keys**

   - Copy `.env.example` to `.env` (or create `config.env`).
   - Add your keys:
     - [OpenAI API key](https://platform.openai.com/api-keys)
     - [Tavily API key](https://app.tavily.com/home) (free tier: 1000 requests)

   ```env
   OPENAI_API_KEY="sk-**********"
   TAVILY_API_KEY="tvly-********"
   ```

3. **Run**

   ```bash
   python run_udaplay.py
   ```

   This will:

   - Load and embed `data/games.json` into ChromaDB (once)
   - Initialize the agent with the three tools (+ optional `get_games`)
   - Run the evaluation test cases and print scores
   - Print an example structured report for “Who developed FIFA 21?”

## Project layout

- `lib/` – Agent framework: `Agent`, `AgentState`, `Run`, messages, `@tool`, `TestCase`, `AgentEvaluator`
- `src/vector_store.py` – ChromaDB vector store manager (RAG)
- `data/games.json` – Game records (title, developer, publisher, release date, platforms, etc.)
- `agent_tools.py` – Tools: `retrieve_game`, `evaluate_retrieval`, `game_web_search`
- `reporting.py` – Final answer extraction and formatted report with sources
- `run_udaplay.py` – Env load, store init, agent build, test cases, evaluation loop

## Example questions

- “Who developed FIFA 21?” → EA Vancouver (from dataset)
- “When was God of War Ragnarok released?” → 2022-11-09 (from dataset)
- “What platform was Pokémon Red launched on?” → Game Boy (from dataset)
- “What is Rockstar Games working on right now?” → Uses RAG + web search (e.g. GTA VI)

## Evaluation

Test cases are defined in `run_udaplay.py`. The script runs:

1. **Black box**: Compares the final answer to a reference (overlap / substring).
2. **Single step**: Checks that expected tools (e.g. `retrieve_game`, `game_web_search`) were used.
3. **Trajectory**: Checks step count and that a non-empty answer was produced.

Scores and pass/fail are printed after each run.
# Udaplay_chromDB
