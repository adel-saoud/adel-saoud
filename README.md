<div align="center">

# Adel Saoud

### Lead AI Engineer @ SFEIR · on mission at Decathlon France

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=58A6FF&center=true&vCenter=true&width=780&lines=Lead+AI+Engineer+%C2%B7+SFEIR+%C2%B7+on+mission+at+Decathlon+France;Multi-agent+assistant+%C2%B7+87+countries+%C2%B7+44+languages;Agents+%C2%B7+Quality+%C2%B7+Cost+%C2%B7+Privacy)](https://git.io/typing-svg)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-adel--saoud-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/adel-saoud)

</div>

---

## About

I'm Lead AI Engineer at **SFEIR**, a French IT consulting firm, currently on mission at **Decathlon France** building **DaiLY**, Decathlon's multi-agent assistant for internal HR and training procedures. It runs in Google Chat, supports 44 languages and is available to 118,000 employees in 87 countries for training procedures, and in France for HR procedures. Before SFEIR, I spent more than four years at Decathlon: HR process automation in France, then the marketplace connector platform in London (8 Java microservices, £2.6M in sales in 2024).

I work embedded inside client teams, owning delivery end-to-end. My open-source projects tackle problems I've met running LLMs in production: cost and routing, quality evaluation, privacy-safe RAG and multi-agent controls.

- 🛠️ AI agents · multi-agent systems · RAG · LLMOps · evaluation pipelines
- 🎓 [Claude Certified Developer - Foundations](https://www.credly.com/badges/6af779f8-90ef-436c-b4cf-0cd50c5f2af1) (Anthropic)
- 🌍 🇫🇷 French (native) · 🇬🇧 English (C2) · 🇪🇸 Spanish

---

## 🏆 Missions

### DaiLY · GenAI mission @ Decathlon France (via SFEIR) · *2026 · proprietary*
Technical lead of DaiLY, built from scratch as the only full-time developer: proof of concept to production in three months, live since May 2026. Available to **118,000 employees in 87 countries** for training procedures, and in France for HR and Workday procedures.
- **Architecture:** a coordinator routes each question to specialised agents over the **A2A protocol** on Cloud Run, built with Google ADK and Gemini (Vertex AI); new agents plug in without changing it
- **RAG:** Vertex AI Search over internal HR and training procedures, bringing together information scattered across **280+ internal tools**, with a check of the sources before every reply
- **Evaluation:** **800+ golden test cases** scored with LLM-as-a-judge, **97% or more** per agent; the lead agent's score rose from **about 60% to over 97%** as the agent, the test cases and the scoring rules evolved. Failures diagnosed from production traces become new test cases, and CI blocks regressions
- **Scale:** from **5 to 44 languages**; median response time cut by **more than a third** with a Gemini 3 migration and faster message delivery
- **Security:** Google Model Armor guardrails, prompt-injection and jailbreak tests, IAM-secured calls between agents, fail-closed PII redaction on LLM traces, EU data residency, keyless CI/CD (GitHub Actions + Workload Identity Federation)
- **Operations:** 2-layer kill switch (5–10s Cloud Run cutoff + 30s TTL registry toggle, no redeploy), production alerting in Terraform, answer quality tracked in BigQuery for each prompt version, 1,500+ automated tests
- **Leadership:** 29 architecture decision records, technical alignment with Decathlon NL and ES on RAG architecture

### Marketplace platform · Software Engineer @ Decathlon UK · *2023–2026 · proprietary*
Built and ran Decathlon's e-commerce marketplace connector platform from London.
- 8 Java/Spring Boot microservice connectors for partners in the UK, South Korea and Switzerland: **£2.6M in sales (GMV)** in 2024
- Glovo connector for Spain: **€528K GMV** since August 2025
- Cloud Firestore logging that tracks **40,000+ product updates a day**
- Onboarding time per new marketplace: **8 weeks → 4 weeks**
- During my 2023 summer internship: a user-management interface in Google Apps Script that cut fraudulent transactions by **90% across the 90 UK stores**

### Software Engineering · Decathlon France · *2021–2023 · proprietary*
Automation of HR processes and internal tooling.
- Built a Java/Spring Boot aggregator integrating with Greenhouse webhooks, cutting manual data entry by 50%
- Streamlined contract generation and internal API workflows

---

## ✅ Open-source projects

Six repos that work as one system for running LLMs in production: meter and route every call, keep personal data out, run agents with production controls, then turn their traces into eval cases that block a bad merge. Each repo keeps a written log of its design decisions.

### [agent-mesh](https://github.com/adel-saoud/agent-mesh)
A shopping and after-sales assistant built as a small multi-agent system (LangGraph coordinator, Pydantic AI specialists, A2A and MCP), with signed agent cards, human approval before any write and a kill switch per agent.

> [design decisions](https://github.com/adel-saoud/agent-mesh/blob/main/docs/adr/README.md)

### [llm-regression-detector](https://github.com/adel-saoud/llm-regression-detector)
A CI quality gate that scores your LLM on a golden dataset on every pull request that changes a prompt or the dataset, and blocks the merge when the drop is statistically real, using Wilson 95% confidence intervals.

> **Flags a -30 pp drop (86.8% to 56.6%) as critical on the incident-triage demo (mock model)** · [design decisions](https://github.com/adel-saoud/llm-regression-detector/blob/main/docs/adr/README.md)

### [trace-to-golden](https://github.com/adel-saoud/trace-to-golden)
Turns production LLM traces (OpenTelemetry GenAI, MLflow), including those from llm-gateway and agent-mesh, into reviewed, PII-free golden cases that llm-regression-detector runs in CI.

> [design decisions](https://github.com/adel-saoud/trace-to-golden/blob/main/docs/adr/README.md)

### [guardian-rag](https://github.com/adel-saoud/guardian-rag)
A RAG pipeline that redacts PII at ingestion, screens queries and documents for prompt injection, and audits every answer before it reaches the user.

> **100% PII recall, 0.93 precision on a 91-entity synthetic corpus; LLM judge checked against 30 hand-labelled cases (Cohen's kappa 0.73)** · [design decisions](https://github.com/adel-saoud/guardian-rag/blob/main/docs/adr/README.md)

### [llm-gateway](https://github.com/adel-saoud/llm-gateway)
An OpenAI-compatible gateway that splits LLM spend across the four stages of a RAG pipeline (retrieval, reranking, generation, evaluation), with provider fallback, circuit breakers and Redis rate limits.

> **2.14 ms p50 gateway overhead per request; one worker holds 250 req/s at p99 6 ms** · [design decisions](https://github.com/adel-saoud/llm-gateway/blob/main/docs/adr/README.md)

### [llm-cost-autopilot](https://github.com/adel-saoud/llm-cost-autopilot)
A router the gateway can call to send each request to the cheapest capable model, with a background verifier that checks the cheap answers.

> **1.3% cost reduction on 1,000 requests, 500 of them real NQ-Open questions (simulated pricing)** · [design decisions](https://github.com/adel-saoud/llm-cost-autopilot/blob/main/docs/adr/README.md)

---

## 💻 Tech stack

- <b>AI &amp; agents:</b> <img src="https://unpkg.com/@lobehub/icons-static-png@1.97.1/light/gemini-color.png" width="16" height="16" alt="" /> Gemini · <img src="https://unpkg.com/@lobehub/icons-static-png@1.97.1/light/vertexai-color.png" width="16" height="16" alt="" /> Vertex AI · <picture><source media="(prefers-color-scheme: dark)" srcset="https://unpkg.com/@lobehub/icons-static-png@1.97.1/dark/openai.png" /><img src="https://unpkg.com/@lobehub/icons-static-png@1.97.1/light/openai.png" width="16" height="16" alt="" /></picture> OpenAI · <img src="https://unpkg.com/@lobehub/icons-static-png@1.97.1/light/claude-color.png" width="16" height="16" alt="" /> Claude · <picture><source media="(prefers-color-scheme: dark)" srcset="https://unpkg.com/@lobehub/icons-static-png@1.97.1/dark/ollama.png" /><img src="https://unpkg.com/@lobehub/icons-static-png@1.97.1/light/ollama.png" width="16" height="16" alt="" /></picture> Ollama · <img src="https://unpkg.com/@lobehub/icons-static-png@1.97.1/light/huggingface-color.png" width="16" height="16" alt="" /> Hugging Face · Google ADK · LangGraph · Pydantic AI · A2A protocol · MCP
- <b>RAG, evals &amp; safety:</b> <img src="https://cdn.simpleicons.org/qdrant" width="16" height="16" alt="" /> Qdrant · <img src="https://cdn.simpleicons.org/mlflow" width="16" height="16" alt="" /> MLflow · <img src="https://cdn.simpleicons.org/databricks" width="16" height="16" alt="" /> Databricks · <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/opentelemetry/ffffff" /><img src="https://cdn.simpleicons.org/opentelemetry" width="16" height="16" alt="" /></picture> OpenTelemetry · Vertex AI Search · LLM-as-a-judge · Presidio · GLiNER · Model Armor
- <b>Backend:</b> <img src="https://cdn.simpleicons.org/python" width="16" height="16" alt="" /> Python · <img src="https://cdn.simpleicons.org/fastapi" width="16" height="16" alt="" /> FastAPI · <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/openjdk/ffffff" /><img src="https://cdn.simpleicons.org/openjdk" width="16" height="16" alt="" /></picture> Java · <img src="https://cdn.simpleicons.org/spring" width="16" height="16" alt="" /> Spring Boot · <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/apachekafka/ffffff" /><img src="https://cdn.simpleicons.org/apachekafka" width="16" height="16" alt="" /></picture> Kafka
- <b>Cloud &amp; data:</b> <img src="https://cdn.simpleicons.org/googlecloud" width="16" height="16" alt="" /> Google Cloud · <img src="https://cdn.simpleicons.org/googlebigquery" width="16" height="16" alt="" /> BigQuery · <img src="https://cdn.simpleicons.org/firebase" width="16" height="16" alt="" /> Firestore · <img src="https://cdn.simpleicons.org/terraform" width="16" height="16" alt="" /> Terraform · <img src="https://cdn.simpleicons.org/docker" width="16" height="16" alt="" /> Docker · <img src="https://cdn.simpleicons.org/githubactions" width="16" height="16" alt="" /> GitHub Actions · <img src="https://cdn.simpleicons.org/postgresql" width="16" height="16" alt="" /> PostgreSQL · <img src="https://cdn.simpleicons.org/redis" width="16" height="16" alt="" /> Redis · <img src="https://cdn.simpleicons.org/prometheus" width="16" height="16" alt="" /> Prometheus · <img src="https://cdn.simpleicons.org/grafana" width="16" height="16" alt="" /> Grafana · Cloud Run

---

<div align="center">

### Let's connect

Happy to chat about RAG, multi-agent systems, evaluation, and LLMOps.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-adel--saoud-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/adel-saoud)

</div>
