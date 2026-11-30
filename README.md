# Multi-Agent Medical Staffing & Shift Allocation

An explainable Python-based staffing allocation system that evaluates healthcare staff against open shifts using specialist pipeline stages, explicit eligibility constraints, deterministic assignment logic, and a REST API.

> **Demo / portfolio project:** Uses synthetic data and is not a clinical, employment, or regulatory decision system. Any real deployment would require human review, privacy controls, credential validation, local labor-law rules, rest-period requirements, and organization-specific policies.

## Why this project

This project demonstrates how an AI/automation solution can combine:

- business rules and hard constraints
- agent-style task decomposition
- explainable decision outputs
- structured data validation
- REST API delivery
- automated testing

The design deliberately keeps qualification and hour constraints deterministic so a future LLM layer cannot override safety-critical business rules.

## Architecture

```mermaid
flowchart TD
    A[Staff + Open Shifts] --> B[Demand Analysis]
    B --> C[Eligibility Evaluation]
    C --> D[Allocation]
    D --> E[Compliance Audit]
    E --> F[Explainable Allocation Report]
    F --> G[FastAPI]
```

## Current capabilities

- Demand-analysis, eligibility, allocation, and compliance-audit stages
- Role and skill matching
- Availability checks
- Maximum weekly-hours constraint
- Priority-aware shift processing
- Explainable assignment decisions
- Reasons for unfilled shifts
- FastAPI REST endpoints
- Swagger / OpenAPI documentation
- Automated tests for allocation rules
- Deterministic results for repeatable demos

## Allocation logic

1. Match the required role.
2. Check staff availability.
3. Require all skills listed for the shift.
4. Reject assignments that exceed maximum weekly hours.
5. Process higher-priority shifts first.
6. Among eligible candidates, prefer the lowest current-hours / maximum-hours ratio.
7. Break ties deterministically by staff ID.
8. Return an explainable allocation result.

## API

- `GET /health` — service health
- `GET /demo-data` — synthetic staff and shift data
- `POST /allocate` — execute the allocation pipeline

Run locally:

```bash
python -m venv .venv

# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS/Linux
source .venv/bin/activate

pip install -r requirements.txt
uvicorn app.main:app --reload
```

Then open:

```
http://127.0.0.1:8000/docs
```

## Project structure

```text
app/
  __init__.py
  agents.py
  main.py
  models.py

tests/
  test_allocator.py

requirements.txt
```

## Roadmap

The repository is intentionally separated into a deterministic decision layer and optional AI capabilities.

- [ ] PostgreSQL persistence
- [ ] LangChain / LangGraph conversational intake layer
- [ ] OpenAI tool calling for natural-language requests
- [ ] Human approval workflow
- [ ] Authentication and role-based access control
- [ ] Rest-period and consecutive-shift constraints
- [ ] Docker + CI/CD
- [ ] LangSmith tracing for optional LLM workflows
- [ ] Deployment architecture

## Engineering principles

**AI where it helps, deterministic rules where they matter.**

An LLM can interpret natural-language requests or generate explanations, but hard eligibility constraints should remain testable and enforceable in code.

## Portfolio relevance

This project demonstrates skills relevant to:

**AI Engineering · Agentic Systems · Python · FastAPI · Automation · Decision Support · Business Rules · Testing**
