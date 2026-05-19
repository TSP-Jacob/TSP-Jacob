# Jacob T. Brown

AI automation engineer and founder of [Chardin Systems](https://chardinsystems.com).
I build production LLM systems, full-stack web applications, and data pipelines.

**Current focus:** AI-powered business tools, Claude API integrations, Python data pipelines

**Tech:** Python · TypeScript · C# · Next.js · FastAPI · Supabase · PostgreSQL · Streamlit · REST APIs · Stripe · Claude API

---

### Projects

**[HomeValue](https://chardinsystems.com)** — Full-stack AI home valuation platform. Homeowners chat with Claude (text, voice, photo upload) to get an instant property estimate; the AI calls real estate data APIs in the background and analyzes uploaded photos with Claude Vision. Realtors purchase leads via Stripe. Built with Next.js 16, TypeScript, Supabase, and the Anthropic tool-use API with a streaming SSE agentic loop.

**Coach-C** — AI sales coaching platform for real estate agents. Agents upload call recordings; AssemblyAI transcribes and diarizes the conversation, then Claude classifies the call type and scores it against a set of coaching guidelines, producing a structured report. Agents can also chat directly with the AI, which uses RAG (OpenAI embeddings + pgvector) to pull context from client notes. Stack: Python FastAPI backend, Next.js 15 frontend, Supabase with pgvector, Railway + Vercel.

**Arche Research** — 4-layer Python backtesting engine for ES/NQ futures. Ingests raw tick data (Level 1 trades + Level 2 DOM snapshots) via Parquet files, reconstructs OHLCV bars with order flow metrics, and runs strategy simulations through a fill simulator with configurable slippage and commissions. Includes 25+ pre-built indicators, a genetic parameter optimizer, Monte Carlo robustness testing, walk-forward validation, a Streamlit dashboard, a FastAPI layer, and a tick-accurate market replay tool.

**Regime Dashboard** — Macroeconomic market regime visualization tool. Tracks inflation, employment, yield curve, and Fed policy indicators to classify the current macro environment for discretionary futures traders.

---

📍 Ottawa, Canada · Remote  
🌐 [chardinsystems.com](https://chardinsystems.com)
