# Hi there, I'm Raphael Martins 👋

**AI Solutions Architect | Economics & Applied Machine Learning**

📍 Belo Horizonte, MG, Brazil

I build AI systems end to end: autonomous agents and multi-agent orchestration, local LLMs, RAG with traceable sources, computer vision, predictive models, and the occasional neural network written from scratch in C++. Lately I have also been working on offensive-security tooling and open-data platforms.

---

## 🚀 Public Projects

### 🔐 Security & Offensive Tooling
* **[red-team-skills](https://github.com/raphaelmta/red-team-skills)** — Catalog of 60 skills for Claude Code and Codex covering pentest, source and binary analysis, mobile, vulnerability intelligence, and open-source investigation. Every operational skill stops unless a filled-in engagement contract authorizes it.
* **[sonda-nfc-flipper](https://github.com/raphaelmta/sonda-nfc-flipper)** — Flipper Zero app (C, Momentum firmware) that probes how a phone answers NFC application selection with the screen unlocked, locked, and off, and emulates controlled NDEF tags. Protocol library in pure C with 41 host-side tests.
* **[qwen-strike](https://github.com/raphaelmta/qwen-strike)** — Fully offline pentest CLI on local Qwen models via Ollama: triages enumeration and Nmap output, masks sensitive data, and returns structured JSON action plans (constrained decoding) with mitigation notes and an EDR telemetry risk for each step.

### 🌐 Open Data & Intelligence Platforms
* **[geopolitical-intelligence](https://github.com/raphaelmta/geopolitical-intelligence)** — Open-source (AGPL-3.0) platform that maps connections between companies, partners, candidates, donors, and legislators from Brazilian public sources (Receita Federal, TSE, Câmara, Senado, CVM). Single Go binary on PostgreSQL, NATS JetStream, MinIO, and Keycloak; every link carries its source, reference date, and the SHA-256 of the raw file.
* **[santos-vivos](https://github.com/raphaelmta/santos-vivos)** — Chat with Catholic saints in the first person, with the voice drawn from their own writings and every claim traceable to a cited source. Java 21, Spring Boot, LangChain4j, and Lucene; working proof of concept with St. Thérèse of Lisieux.

### 🤖 Agents & Multi-Agent Systems
* **[multi-agent-langgraph](https://github.com/raphaelmta/multi-agent-langgraph)** — LangGraph assistant with a compliance guard that always runs first, a router, and a RAG agent over ChromaDB that admits when it has no supporting documents.
* **[EC-Locaweb](https://github.com/raphaelmta/EC-Locaweb)** — AIOps for incident management (FIAP Enterprise Challenge 2026 with Locaweb): a conversational agent (Google ADK + Gemini) backed by four models for volume forecasting, SLA-violation risk, anomaly detection, and incident clustering.
* **[agent-adk-java](https://github.com/raphaelmta/agent-adk-java)** — Stock market analysis agent in Java with Google's Agent Development Kit and Gemini: fundamental analysis and portfolio tools plus a web-search sub-agent.
* **[sql-agent](https://github.com/raphaelmta/sql-agent)** — Natural language to SQL over PostgreSQL with LangGraph and GPT-4o: query safety validation, plain-language explanation of results, and charts in a Streamlit UI.
* **[clickbus-agent](https://github.com/raphaelmta/clickbus-agent)** — Streamlit analytics app with an AI agent that answers questions over ClickBus challenge data in BigQuery.
* **[crew-fin-mkt](https://github.com/raphaelmta/crew-fin-mkt)** — Desktop app (Tkinter) where a CrewAI team turns a briefing into financial content, with SEO optimization and a distribution strategy.

### 🧠 Local LLMs & RAG
* **[Qwen-Desenvolvedor-Local](https://github.com/raphaelmta/Qwen-Desenvolvedor-Local)** — `lda`, a local coding agent on Ollama that reads, edits, and searches a repository, runs the tests until they pass, asks before sensitive actions, and keeps backups to undo changes.
* **[assistente-contratos](https://github.com/raphaelmta/assistente-contratos)** — Chat over legal contracts (.docx) with RAG, LlamaIndex, and `deepseek-r1` running locally through Ollama.
* **[Modelo-URL](https://github.com/raphaelmta/Modelo-URL)** — Legal Q&A agent that builds a ChromaDB vector store from any legal web page and answers with a local Llama 3.2 model.

### 🛰️ Computer Vision & Remote Sensing
* **[orbital-sentinel](https://github.com/raphaelmta/orbital-sentinel)** — Environmental monitoring platform (FIAP Global Solution 2025): real satellite data from NASA, INPE, and ESA, a dimensional data warehouse, YOLOv8 image analysis, and a Gemini multi-agent system behind a FastAPI dashboard.
* **[gods-eye](https://github.com/raphaelmta/gods-eye)** — Multi-agent license plate reader: YOLO detection, EasyOCR with validation of Brazilian plate formats (old and Mercosul), and annotated output, orchestrated by Google ADK with Gemini.
* **[retirafacil](https://github.com/raphaelmta/retirafacil)** — Face recognition to unlock pickup lockers (MTCNN + FaceNet, compared against two YOLOv8-face pipelines) and value-weighted K-Means to decide where to build pickup centers. FIAP PBL project.

### 📈 Predictive Modeling
* **[safra-sentinel](https://github.com/raphaelmta/safra-sentinel)** — Crop-failure alerts for family farming in the Brazilian Semiarid (FIAP Global Solution 2026): NASA satellite climate data crossed with IBGE harvest history, a gradient boosting model selected by PR-AUC, and a risk-map dashboard.
* **[modelo-vale-yfinance](https://github.com/raphaelmta/modelo-vale-yfinance)** — Hybrid LSTM + Transformer + GRU model for stock prices on Yahoo Finance data, with technical indicators, 90-day forecasts, and strategy reports.
* **[MachineLearning-JS](https://github.com/raphaelmta/MachineLearning-JS)** — React dashboard that trains an LSTM in the browser with TensorFlow.js to forecast asset prices, with candlestick charts and a return simulator.

### ⚙️ Built from Scratch
* **[Trsanformers-CPP](https://github.com/raphaelmta/Trsanformers-CPP)** — "bumblebee": a complete Transformer in pure C++20, with tokenizer, embeddings, self-attention, encoder, decoder, and cross-entropy loss, using no ML framework.
* **[DeepLearnig-CPP](https://github.com/raphaelmta/DeepLearnig-CPP)** — Convolutional neural network from scratch in C++20, trained on MNIST, with backpropagation verified by numerical gradient checks.

### 🧩 Full Stack & Early Work
* **[IN-hotel](https://github.com/raphaelmta/IN-hotel)** — Hotel management system (rooms, guests, reservations, dashboard) with a FastAPI backend and a Next.js + TypeScript frontend.
* First Python exercises: [jokenpo](https://github.com/raphaelmta/jokenpo), [cadastro_alunos](https://github.com/raphaelmta/cadastro_alunos), [cadastro-produtos](https://github.com/raphaelmta/cadastro-produtos).

---

## 🛠️ Tech Stack

* **Agents & GenAI:** LangGraph, LangChain, LangChain4j, CrewAI, Google ADK, LlamaIndex, RAG, tool calling, Claude Code skills, local models with Ollama (Qwen, Llama, DeepSeek).
* **Languages:** Python, Go, Java, C, C++, TypeScript/JavaScript, SQL.
* **ML & Vision:** scikit-learn, TensorFlow/Keras, TensorFlow.js, YOLO (Ultralytics), FaceNet, EasyOCR, time series forecasting, clustering.
* **Backend & Data:** FastAPI, Spring Boot, Next.js, Streamlit, PostgreSQL, BigQuery, ChromaDB, Lucene, NATS JetStream, MinIO, Keycloak.
* **Platforms & Tooling:** Linux (Fedora), Docker, Git, Google Cloud (Vertex AI), Flipper Zero (ufbt).

---


* **LinkedIn:** [linkedin.com/in/raphaelmta](https://linkedin.com/in/raphaelmta)
* **GitHub:** [@raphaelmta](https://github.com/raphaelmta)
