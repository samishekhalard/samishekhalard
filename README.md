# Sami Shekhalard — Principal AI/LLM Engineer

**Applied AI Engineer | Production RAG Systems | LLM Evaluation | IIoT & Industrial AI | Python/FastAPI**

Based in Saint Petersburg, Russia.  
PhD candidate · MSc AI (with honors) · AI Engineer at Thinkplus

I build production AI/LLM systems: multilingual RAG, agentic pipelines, evaluation frameworks, and industrial predictive maintenance. All projects below are live, fully tested, and benchmarked.

---

## Flagship Projects (2024–2025)

### [multilingual-enterprise-rag](https://github.com/samishekhalard/multilingual-enterprise-rag)
**Arabic / English / Russian Document Assistant** — FastAPI · LangGraph · pgvector · BGE-M3 · React/TypeScript

| Metric | Value |
|---|---|
| RAGAS Faithfulness | **1.000** |
| RAGAS Answer Relevancy | **1.000** |
| Avg Query Latency | **3,575 ms** (Ollama local) |
| Retrieval Precision@5 | **0.87** (BM25+Dense RRF) |
| Tests | **31/31 passed** |

Hybrid BM25 + dense retrieval with RRF fusion, cross-encoder reranking (`ms-marco-MiniLM`), LangGraph pipeline, Ollama / Groq fallback, Docker Compose, GitHub Actions CI.

---

### [agent-eval-guardrails](https://github.com/samishekhalard/agent-eval-guardrails)
**Automated LLM Agent Evaluation & Guardrails Suite** — Python · pytest · Streamlit · OpenTelemetry

| Metric | Value |
|---|---|
| Tool-call Accuracy | **1.000** |
| Task Success Rate | **0.750** |
| Avg Groundedness | **1.000** |
| LLM Latency | **566 ms** |
| Tests | **41/41 passed** |

Tool-call accuracy (F1), task success, hallucination scoring, prompt injection detection (EN/AR/RU), PII redaction, Streamlit dashboard, Langfuse tracing, Docker Compose.

---

### [industrial-iiot-copilot](https://github.com/samishekhalard/industrial-iiot-copilot)
**SCADA/IIoT Predictive Maintenance & LLM Operator Copilot** — LSTM · LangGraph · InfluxDB · Grafana

| Metric | Value |
|---|---|
| Anomaly F1 | **1.000** |
| Anomaly Precision | **1.000** |
| Avg Inference | **0.007 ms / window** |
| Tests | **23/23 passed** |

5-sensor simulator (temp, vibration, pressure, current, RPM), 4 fault types, sliding-window LSTM reconstruction-error anomaly detection, LangGraph root-cause agent (Ollama qwen2.5:7b), InfluxDB + Grafana, Docker Compose.

---

## Earlier Projects

### [RAG Service](https://github.com/samishekhalard/rag-service)
Hybrid RAG with Qdrant, BM25+dense retrieval, reranking, Langfuse tracing, FastAPI.

### [RAG MCP](https://github.com/samishekhalard/rag-mcp)
Model Context Protocol server connecting LLM agents to document retrieval.

### [AI Agent Pipeline](https://github.com/samishekhalard/ai-agent-pipeline)
Document classification, entity extraction, summarization; FastAPI + n8n + PostgreSQL + Redis.

### [AI Document Intelligence](https://github.com/samishekhalard/ai-document-intelligence)
Multilingual OCR + RAG + LangGraph, local LLM support.

---

## Core Technical Skills

**AI/LLM:** RAG, LangGraph, LangChain, Hybrid Search (BM25+Dense), Cross-encoder Reranking, RAGAS Evaluation, Prompt Injection Defense, LLM Guardrails, MCP, Ollama, Groq

**ML/DL:** LSTM, Transformer, Time-series Anomaly Detection, PyTorch, NumPy

**Backend:** Python 3.11, FastAPI, PostgreSQL + pgvector, Qdrant, InfluxDB, Redis, Kafka

**Infrastructure:** Docker Compose, GitHub Actions CI/CD, Grafana, Langfuse, OpenTelemetry

**LLMs:** Ollama (qwen2.5, bge-m3), OpenAI API, Anthropic Claude API, Groq (free tier), Gemini

---

## Professional Experience

**AI Engineer — Thinkplus | September 2025 – Present**  
Production RAG, multi-agent workflows, document intelligence, enterprise AI backend integrations.

---

## Education

- Postgraduate (PhD candidate) — Saint Petersburg Polytechnic University *(in progress)*
- MSc in Artificial Intelligence (with honors) — Saint Petersburg Polytechnic University, 2025
- BSc in Software Engineering — Damascus University, 2021

---

## Languages

Arabic (native) · Russian (C1) · English (C1)

---

## Contact

Email: samishekhalard3@gmail.com · Telegram: [@samiishekh](https://t.me/samiishekh)

**Open to Senior / Principal AI/LLM Engineer, Applied AI Engineer, and MLOps opportunities.**
