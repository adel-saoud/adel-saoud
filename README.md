<div align="center">

# Adel Saoud

### Lead AI Engineer @ SFEIR · on mission at Decathlon France

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=58A6FF&center=true&vCenter=true&width=780&lines=Lead+AI+Engineer+%C2%B7+SFEIR+%C2%B7+on+mission+at+Decathlon+France;Multi-agent+assistant+%C2%B7+30%2C000%2B+employees+%C2%B7+97%25%2B+rubric+pass;Agents+%C2%B7+Quality+%C2%B7+Cost+%C2%B7+Privacy)](https://git.io/typing-svg)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-adel--saoud-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/adel-saoud)

</div>

---

## About

I'm Lead AI Engineer at **SFEIR**, a French IT consulting firm, currently on mission at **Decathlon France** building **DaiLY**, Decathlon's multi-agent assistant for internal HR, Workday and training procedures. It runs in Google Chat, is available to 30,000+ employees and answers in 5 languages. A systematic eval pipeline lifted its lead agent's rubric pass rate from about 60% to over 97%. Before joining SFEIR, I spent more than four years inside Decathlon: first in France on internal HR tooling, then in the UK building the e-commerce marketplace platform that drove £2.6M GMV in 2024.

I work embedded inside client teams, owning delivery end-to-end. My open-source projects tackle problems I've met running LLMs in production: cost and routing, quality evaluation, privacy-safe RAG and multi-agent controls.

- 🛠️ Multi-agent systems · RAG · LLMOps · evaluation pipelines
- 🌍 🇫🇷 French (native) · 🇬🇧 English (C2) · 🇪🇸 Spanish

---

## ✅ Open-source projects

Six repos that work as one system for running LLMs in production: meter and route every call, keep personal data out, run agents with production controls, then turn their traces into eval cases that block a bad merge. Each repo keeps a written log of its design decisions.

### [llm-gateway](https://github.com/adel-saoud/llm-gateway)
An OpenAI-compatible gateway that splits LLM spend across the four stages of a RAG pipeline (retrieval, reranking, generation, evaluation), with provider fallback, circuit breakers and Redis rate limits.

> **2.14 ms p50 gateway overhead per request; one worker holds 250 req/s at p99 6 ms** · [design decisions](https://github.com/adel-saoud/llm-gateway/blob/main/docs/adr/README.md)

### [llm-cost-autopilot](https://github.com/adel-saoud/llm-cost-autopilot)
A router the gateway can call to send each request to the cheapest capable model, with a background verifier that checks the cheap answers.

> **1.3% cost reduction on 1,000 requests, 500 of them real NQ-Open questions (simulated pricing)** · [design decisions](https://github.com/adel-saoud/llm-cost-autopilot/blob/main/docs/adr/README.md)

### [llm-regression-detector](https://github.com/adel-saoud/llm-regression-detector)
A CI quality gate that scores your LLM on a golden dataset on every pull request and blocks the merge when the drop is statistically real, using Wilson 95% confidence intervals.

> **Flags a -30 pp drop (86.8% to 56.6%) as critical on the incident-triage demo (mock model)** · [design decisions](https://github.com/adel-saoud/llm-regression-detector/blob/main/docs/adr/README.md)

### [guardian-rag](https://github.com/adel-saoud/guardian-rag)
A RAG pipeline that redacts PII at ingestion, screens queries and documents for prompt injection, and audits every answer before it reaches the user.

> **100% PII recall, 0.93 precision on a 91-entity synthetic corpus** · [design decisions](https://github.com/adel-saoud/guardian-rag/blob/main/docs/adr/README.md)

### [agent-mesh](https://github.com/adel-saoud/agent-mesh)
A shopping and after-sales assistant built as a small multi-agent system (LangGraph coordinator, Pydantic AI specialists, A2A and MCP), with signed agent cards, human approval before any write and a kill switch per agent.

> [design decisions](https://github.com/adel-saoud/agent-mesh/blob/main/docs/adr/README.md)

### [trace-to-golden](https://github.com/adel-saoud/trace-to-golden)
Turns traces from the gateway and agent-mesh into reviewed, PII-free golden cases that llm-regression-detector runs in CI.

> [design decisions](https://github.com/adel-saoud/trace-to-golden/blob/main/docs/adr/README.md)

---

## 🏆 Missions

### DaiLY · GenAI mission @ Decathlon France (via SFEIR) · *2026 · proprietary*
Lead AI Engineer on DaiLY, a multi-agent assistant for internal HR, Workday and training procedures in Google Chat, available to 30,000+ employees in France and answering in 5 languages. Built from scratch, in production since May 2026.
- Coordinator + **4 specialized sub-agents** (2 in production, 2 in beta) over the **A2A protocol** on Cloud Run, built on Google ADK and Gemini (Vertex AI)
- Vertex AI Search RAG pipeline over **100+ HR policy documents**, unifying HR knowledge scattered across **280+ internal tools**; every answer passes a grounding-evidence gate before reply
- LLM-as-Judge eval pipeline: **800+ golden cases** across 4 agents + a coordinator routing suite, **92 to 100% rubric pass** per agent; the lead agent went from **about 60% to over 97%**
- Production security: prompt-injection screening (Google Model Armor), signed agent-to-agent calls, fail-closed PII redaction on LLM traces, EU data residency
- 2-layer production kill switch (5–10s Cloud Run cutoff + 30s TTL registry toggle, no redeploy) · keyless CI/CD via GitHub Actions + Workload Identity Federation
- BigQuery observability tying answer quality to the exact prompt revision (per-prompt-hash, per-model, per-cost-center)
- Technical alignment with Decathlon NL and ES on cross-country RAG architecture

### Marketplace platform · Software Engineer @ Decathlon UK · *2023–2026 · proprietary*
Built the e-commerce marketplace connector platform across three countries.
- 8 Java/Spring Boot microservice connectors across UK, South Korea, and Switzerland
- **£2.6M GMV** in 2024 · **€528K GMV** on the Glovo connector since August 2025
- **40,000+ product updates/day** via Cloud Firestore
- Onboarding time per new marketplace: **8 weeks → 4 weeks**
- Built a cost-free user-management interface in Google Apps Script: **90% reduction in fraudulent transactions across all 90 UK retail stores**

### Software Engineering · Decathlon France · *2021–2023 · proprietary*
Automation of HR processes and internal tooling.
- Built a Java/Spring Boot aggregator integrating with Greenhouse webhooks, cutting manual data entry by 50%
- Streamlined contract generation and internal API workflows

---

## 💻 Tech stack

- <b>AI &amp; agents:</b> <img src="https://unpkg.com/@lobehub/icons-static-png@1.97.1/light/gemini-color.png" width="16" height="16" alt="" /> Gemini · <img src="https://unpkg.com/@lobehub/icons-static-png@1.97.1/light/vertexai-color.png" width="16" height="16" alt="" /> Vertex AI · <picture><source media="(prefers-color-scheme: dark)" srcset="https://unpkg.com/@lobehub/icons-static-png@1.97.1/dark/openai.png" /><img src="https://unpkg.com/@lobehub/icons-static-png@1.97.1/light/openai.png" width="16" height="16" alt="" /></picture> OpenAI · <img src="https://unpkg.com/@lobehub/icons-static-png@1.97.1/light/claude-color.png" width="16" height="16" alt="" /> Claude · <picture><source media="(prefers-color-scheme: dark)" srcset="https://unpkg.com/@lobehub/icons-static-png@1.97.1/dark/ollama.png" /><img src="https://unpkg.com/@lobehub/icons-static-png@1.97.1/light/ollama.png" width="16" height="16" alt="" /></picture> Ollama · <img src="https://unpkg.com/@lobehub/icons-static-png@1.97.1/light/huggingface-color.png" width="16" height="16" alt="" /> Hugging Face · Google ADK · A2A protocol
- <b>RAG, evals &amp; safety:</b> <img src="https://cdn.simpleicons.org/qdrant" width="16" height="16" alt="" /> Qdrant · <img src="https://cdn.simpleicons.org/mlflow" width="16" height="16" alt="" /> MLflow · <img src="https://cdn.simpleicons.org/databricks" width="16" height="16" alt="" /> Databricks · <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/opentelemetry/ffffff" /><img src="https://cdn.simpleicons.org/opentelemetry" width="16" height="16" alt="" /></picture> OpenTelemetry · Vertex AI Search · LLM-as-Judge · Presidio · GLiNER · Model Armor
- <b>Backend:</b> <img src="https://cdn.simpleicons.org/python" width="16" height="16" alt="" /> Python · <img src="https://cdn.simpleicons.org/fastapi" width="16" height="16" alt="" /> FastAPI · <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/openjdk/ffffff" /><img src="https://cdn.simpleicons.org/openjdk" width="16" height="16" alt="" /></picture> Java · <img src="https://cdn.simpleicons.org/spring" width="16" height="16" alt="" /> Spring Boot · <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/apachekafka/ffffff" /><img src="https://cdn.simpleicons.org/apachekafka" width="16" height="16" alt="" /></picture> Kafka
- <b>Cloud &amp; data:</b> <img src="https://cdn.simpleicons.org/googlecloud" width="16" height="16" alt="" /> Google Cloud · <img src="https://cdn.simpleicons.org/googlebigquery" width="16" height="16" alt="" /> BigQuery · <img src="https://cdn.simpleicons.org/firebase" width="16" height="16" alt="" /> Firestore · <img src="https://cdn.simpleicons.org/terraform" width="16" height="16" alt="" /> Terraform · <img src="https://cdn.simpleicons.org/docker" width="16" height="16" alt="" /> Docker · <img src="https://cdn.simpleicons.org/githubactions" width="16" height="16" alt="" /> GitHub Actions · <img src="https://cdn.simpleicons.org/postgresql" width="16" height="16" alt="" /> PostgreSQL · <img src="https://cdn.simpleicons.org/redis" width="16" height="16" alt="" /> Redis · <img src="https://cdn.simpleicons.org/prometheus" width="16" height="16" alt="" /> Prometheus · <img src="https://cdn.simpleicons.org/grafana" width="16" height="16" alt="" /> Grafana · Cloud Run

---

<div align="center">

### Let's connect

Happy to chat about RAG, multi-agent systems, evaluation, and LLMOps.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-adel--saoud-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/adel-saoud)

</div>
