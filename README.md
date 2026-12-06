### Hi, I'm Surjeet Kumar Parjapati

Python Backend & AI Engineer based in New Delhi (M.Sc. Computer Science, University of Delhi). I build REST APIs, LLM/RAG pipelines, financial data-sync engines, and responsive desktop tools.

#### What I've Built

- **[BookMind AI](https://github.com/surjeetprj/document-intelligence-platform)**  
  Book search, recommendation, and RAG Q&A platform built with **Django REST Framework**, Server-Sent Events (SSE) streaming, **LangChain**, **ChromaDB** (86,192 chapter-aware vector chunks across 48 books), and **Qwen2.5-7B**. Provisioned on **AWS ECS Fargate** behind an ALB using **AWS CDK**, RDS MySQL, private EC2-hosted ChromaDB, S3/CloudFront, and CloudWatch with checksum-verified dataset migration.

- **[Enterprise AI SQL Analyst Agent](https://github.com/surjeetprj/sql-analyst-agent)**  
  Natural-language SQL analytics service built with **FastAPI**, **async PostgreSQL**, **SQLAlchemy**, **LangGraph**, and **Llama 3.3**. Includes semantic schema context, SQL safety filtering, bounded error-driven retries, **LangSmith** tracing, a Streamlit UI, and **GitHub Actions** CI/CD regression gates.

- **Fintech & ERP Products @ Sisoft Technologies (Software Engineer Intern, Jun – Nov 2026)**  
  - **BahiAI:** Gemini/Claude structured Pydantic extraction pipelines (invoices, credit notes, POs) with deterministic GST/HSN checks (`0.01` rounding tolerance), interactive **PySide6** review screens, SQLAlchemy/SQLite persistence, and **TallyPrime HTTP/XML** voucher automation.
  - **BahiMoney:** MSME receivables and reconciliation desktop app built with **PySide6**, **SQLAlchemy**, **Alembic**, and **SQLite**, featuring live Tally XML sync, local read models for offline financial-year filtering, ledger GUID tracking, and a Sync Issue Center.
  - **Innoforia Tally Connector:** Hexagonal Architecture bidirectional sync service between cloud accounting REST APIs (`HTTPX`) and TallyPrime XML endpoints, using a single-threaded Tally gateway, **Huey** task queues, Windows DPAPI credential storage, write-ahead intent recovery, and non-blocking **PySide6** UI workers — backed by **1,030+ offline pytest tests** and Ruff linting.

#### Tech Stack

- **Backend & Data:** Python, FastAPI, Django REST Framework, SQLAlchemy, Alembic, Pydantic, HTTPX, Huey, PostgreSQL, MySQL, SQLite
- **AI & Retrieval:** LangChain, LangGraph, RAG, Gemini / Claude APIs, ChromaDB, Sentence Transformers, LangSmith
- **Desktop, Cloud & Testing:** PySide6 (Qt), Docker, AWS (CDK, ECS Fargate, ALB, RDS, S3, CloudFront), GitHub Actions, pytest, Ruff

#### Connect

- **LinkedIn:** [linkedin.com/in/surjeet-parjapati-222575244](https://www.linkedin.com/in/surjeet-parjapati-222575244/)
- **Email:** `surjeetmsc24@cs.du.ac.in`
- **Status:** Open to full-time Python Backend, AI SaaS, and Fintech/ERP engineering roles (Immediate Joiner — Delhi NCR or relocation)
