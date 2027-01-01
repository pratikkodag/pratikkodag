<img src="assets/header.svg" width="100%" alt="Pratik Kodag. AI/ML engineer. I build LLM agents and retrieval pipelines, and the inference engine underneath them.">

I work at Express Analytics on AI agents, and in my own time I'm writing an inference engine from scratch to understand what happens between a prompt and a token. Before this I interned in data science at Rupeeflo, slice and Signzy. B.Tech, IIIT Senapati, Manipur (2026).

## Experience

<img src="assets/experience.svg" width="100%" alt="Experience. AI/ML Engineer at Express Analytics, June 2026 to present. Data Science Intern at Rupeeflo, January to June 2026. Analyst Intern at Signzy, November 2025 to January 2026. Data Science Intern at slice, February to August 2025. B.Tech at IIIT Senapati, Manipur, 2022 to 2026.">

<details>
<summary>Experience as text</summary>

- **AI/ML Engineer, Express Analytics** (Jun 2026 to present). AI agents and the services around them, with LangGraph, FastAPI and Docker.
- **Data Science Intern, Rupeeflo** (Jan to Jun 2026). Built an automated passport verification system using computer vision, OCR and vision-language models.
- **Analyst Intern, Signzy** (Nov 2025 to Jan 2026). Analysed KYB datasets for business verification workflows.
- **Data Science Intern, slice** (Feb to Aug 2025). Built and deployed a bot for querying RBI regulations with LlamaIndex, FAISS and Azure OpenAI.
- **B.Tech, IIIT Senapati, Manipur** (2022 to 2026).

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

## Skills

<img src="assets/skills.svg" width="100%" alt="Skills. LLM systems: AI agents, LangGraph, Google ADK, MCP, RAG, LlamaIndex, LangChain, FAISS, fine-tuning, inference. Machine learning: PyTorch, deep learning, computer vision, OCR, speech recognition, classical ML. Engineering: Python, FastAPI, SQL, Docker, Kubernetes, MLflow, Git.">

## Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/pratikkodag/pratikkodag/output/snake-dark.svg">
  <img src="https://raw.githubusercontent.com/pratikkodag/pratikkodag/output/snake.svg" width="100%" alt="My GitHub contribution graph, drawn as an animation.">
</picture>

## Contact

[LinkedIn](https://www.linkedin.com/in/pratik-kodag) · kodagpratik1@gmail.com
