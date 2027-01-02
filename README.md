<img src="assets/header.svg" width="100%" alt="Pratik Kodag. AI/ML engineer. I build LLM agents and retrieval pipelines, and the inference engine underneath them.">

I work at Express Analytics on AI agents, and in my own time I'm writing an inference engine from scratch to understand what happens between a prompt and a token. Before this I interned in data science at Rupeeflo, slice and Signzy. B.Tech, IIIT Senapati, Manipur (2026).

<img src="assets/experience.svg" width="100%" alt="Experience. AI/ML Engineer at Express Analytics, June 2026 to present: building AI agents. Data Science Intern at Rupeeflo, January to June 2026: passport verification system and bank statement analyzer. Analyst Intern at Signzy, November 2025 to January 2026: KYB, IEC and EPFO data analysis and vehicle data scripts. Data Science Intern at slice, February to August 2025: LegalBot for RBI regulations and a speech-to-text benchmark for Voice Pay. B.Tech at IIIT Senapati, Manipur, 2022 to 2026. Full details are in the text version below.">

<details>
<summary>Experience as text</summary>

**AI/ML Engineer, Express Analytics** (Jun 2026 to present, remote)
- Building AI agents and the services around them, with LangGraph, FastAPI and Docker.

**Data Science Intern, Rupeeflo** (Jan to Jun 2026, Bengaluru)
- Passport verification system: built an end-to-end automated system to remove manual verification work. Used Qwen3-VL on Ollama for OCR and structured extraction with an enforced schema, and added checksum and rule-based validation to catch tampered or incorrect documents. Reached 78% extraction accuracy on 300 samples and 100% precision in flagging invalid passports.
- Bank statement analyzer: built a pipeline that extracts and normalises financial data from PDFs for loan decisions, checks the integrity of balances, transaction chains and date order, and produces Excel reports with underwriting flags and risk signals.

**Analyst Intern, Signzy** (Nov 2025 to Jan 2026, Bengaluru)
- Analysed KYB datasets to support business verification workflows, checking accuracy and consistency across sources.
- Validated IEC and EPFO records for financial and organisational verification.
- Wrote Python scripts to collect, clean and validate vehicle data for the Auto Tracking product.

**Data Science Intern, slice** (Feb to Aug 2025, Bengaluru)
- Built and deployed a LegalBot for querying RBI regulations with LlamaIndex, FAISS and Azure OpenAI, for legal and compliance teams.
- Built pipelines for scraping RBI documents, ingesting from user uploads and scheduled updates, and metadata-aware retrieval, with a Streamlit interface for search and question answering.
- Tuned prompts to improve tone and answer quality and to give the chatbot a custom persona.
- Ran a proof of concept for the Voice Pay product: benchmarked open-source and proprietary speech-to-text models on word error rate, BLEU and latency. The recommended model was 25% more accurate at transcription than the existing system.

**B.Tech, IIIT Senapati, Manipur** (2022 to 2026)

</details>

## What I'm building

### [llmcarpool](https://github.com/pratikkodag/llmcarpool)

A small LLM inference engine with continuous batching, written from scratch on PyTorch. Requests share one pass through the model and hop in and out at different times, like a carpool.

```bash
pip install llmcarpool
llmcarpool HuggingFaceTB/SmolLM2-135M-Instruct
```

- An OpenAI-compatible server, a live dashboard, and an MCP server so an agent can measure and tune it
- Outputs are tested against the Hugging Face reference; batching never changes what a request gets back
- 95 tests on Linux and Windows, and a [public roadmap](https://github.com/pratikkodag/llmcarpool/issues/39)

<img src="assets/batching.svg" width="100%" alt="Animation of continuous batching: six slots each run a request, and a finished request frees its slot at once for the next one.">

The real thing, under a load test:

![llmcarpool dashboard under load](https://raw.githubusercontent.com/pratikkodag/llmcarpool/main/docs/dashboard.png)

## Other projects

| Project | What it does | Built with |
|---|---|---|
| [SQL-AGENT](https://github.com/pratikkodag/SQL-AGENT) | Answers natural-language questions about portfolio data by planning and running read-only SQL, with an evaluation set | Python, SQLite, Streamlit |
| [AI-Travel-planner](https://github.com/pratikkodag/AI-Travel-planner) | Multi-agent trip planner that researches, drafts an itinerary and waits for human approval before finalising | LangGraph, FastAPI, Groq, Pydantic |
| [DataDiagnostics](https://github.com/pratikkodag/DataDiagnostics) | Data quality checks, statistical tests and interactive charts for a dataset | Python, Streamlit, Docker |
| [stock_price_prediction](https://github.com/pratikkodag/stock_price_prediction) | Stock analysis and forecasting with technical indicators | Python, time-series models |

<img src="assets/skills.svg" width="100%" alt="Skills. LLM systems: AI agents, LangGraph, Google ADK, MCP, RAG, LlamaIndex, LangChain, FAISS, fine-tuning, inference. Machine learning: PyTorch, deep learning, computer vision, OCR, speech recognition, classical ML. Engineering: Python, FastAPI, SQL, Docker, Kubernetes, MLflow, Git.">

## Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/pratikkodag/pratikkodag/output/snake-dark.svg">
  <img src="https://raw.githubusercontent.com/pratikkodag/pratikkodag/output/snake.svg" width="100%" alt="My GitHub contribution graph, drawn as an animation.">
</picture>

## Contact

[LinkedIn](https://www.linkedin.com/in/pratik-kodag) · kodagpratik1@gmail.com
