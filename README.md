### Hi there! This is Jason (Chengyi) Li 👋

**AI Engineer · LLM applications & full-stack development** · New York, NY

I build LLM applications end to end: agent and document-extraction pipelines in Python and FastAPI, React and TypeScript front ends, PostgreSQL data layers, and containerized deployment. I just finished my M.S. in Biostatistics & Data Science at Cornell (Weill Cornell Medicine) in December 14th 2026, and am looking for **AI engineering and forward-deployed engineering roles starting January 2027**.

#### What I'm building now

**ASTRA (Agent System for TRial Automation)** at Weill Cornell Medicine, a multi-agent LLM platform that takes clinical trial staff from a protocol to consent forms, eligibility checklists, EDC configuration and patient pre-screening. *(The code is private to the institution.)*

- Built LLM agents (Python, FastAPI, AWS Bedrock) that turn a protocol PDF into an IRB-ready consent form and eligibility checklist, with schema-driven extraction, missing-field flagging and human review before Word export.
- Built the first protocol-extraction service for screening: eligibility criteria become boolean logic over atomic facts, using chunked map-reduce extraction and a validate-then-repair pass for malformed model output.
- Led the rebuild of the screening UI (React, TypeScript, Hono, Tailwind CSS) into a multi-trial workspace: 20 merged PRs, 250+ automated tests, and CI-built Docker images deployed on the institution's server.

#### Featured projects

| Project | What it is | Stack |
| --- | --- | --- |
| [nextAI](https://github.com/Jason-Li11037/nextAI) | Chat with your PDFs by text or voice: answers grounded in the document (RAG) plus live web-search answers through an MCP tool server | React 19, Express 5, LangChain, OpenAI, MCP |
| [stock-daily](https://github.com/Jason-Li11037/stock-daily) | Claude Code plugin for a rule-based daily stock workflow: the LLM gathers market data and writes the analysis, a tested Python CLI does every calculation, and all trades live in a private git ledger that reconciles to the broker | Claude Code plugin, MCP, Python, pytest, GitHub Actions |
| [DeliverFood](https://github.com/Jason-Li11037/deliverfood) | Full-stack food ordering app with session-based auth, per-user cart caching and Docker packaging | Spring Boot 4, Spring Security, PostgreSQL, React |
| [microSpotify](https://github.com/Jason-Li11037/microSpotify) | Spotify-style Android app (in progress) with MVVM and a Ktor backend | Kotlin, Jetpack Compose, Hilt, Retrofit, Ktor |

#### Tech I work with

- **LLM applications:** agents, structured extraction, prompt and schema design, RAG, MCP, AWS Bedrock
- **Backend:** Python, FastAPI, PostgreSQL, SQL, REST APIs
- **Frontend:** React, TypeScript, Tailwind CSS
- **Delivery:** Docker, GitHub Actions, automated testing (pytest, Vitest)
- **Also:** R, Java, Stata, Power BI

#### Background

- M.S. Biostatistics & Data Science, Cornell University (Weill Cornell Medicine), Dec 2026
- B.S. Applied Mathematics (Computer Science track), Duke Kunshan University / Duke University, 2025
- Previously: LLM fine-tuning and defect detection for manufacturing quality control at Continental AG; biosignal data systems at Duke's Precision Health Medicine Observation Lab

[LinkedIn](https://www.linkedin.com/in/jsli11037)
