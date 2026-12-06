# SentinelAI

**Hybrid Support Ticket Triage & SLA Breach Prediction System**

SentinelAI is an end-to-end AI-powered support ticket triage system that combines machine learning with a retrieval-augmented investigation agent.

## Problem Statement

Customer support teams often struggle to identify tickets that are likely to breach their Service Level Agreements (SLAs). Late identification can result in poor customer experience and inefficient ticket management.

## Proposed Solution

SentinelAI aims to:

- Predict SLA breach probability using historical support ticket data.
- Identify high-risk tickets using a cost-aware ML routing mechanism.
- Retrieve similar historical incidents using Retrieval-Augmented Generation (RAG).
- Extract structured investigation insights using Pydantic.
- Generate evidence-grounded investigation summaries using LangGraph.

## Architecture

**Support Ticket → Feature Engineering → LightGBM Prediction → Risk Router → RAG Retrieval → LangGraph Investigation**

The ML model will handle initial risk prediction. The LLM-based investigation workflow will be triggered selectively for high-risk tickets.

## Technology Stack

| Component       | Technology                      |
| --------------- | ------------------------------- |
| Programming     | Python                          |
| ML              | LightGBM, Scikit-learn          |
| NLP             | Sentence Transformers           |
| GenAI           | LangGraph, LLM                  |
| Vector Database | ChromaDB                        |
| Backend         | FastAPI                         |
| Database        | PostgreSQL                      |
| Frontend        | React, TypeScript, Tailwind CSS |
| Deployment      | Docker                          |

## Evaluation Goals

- Precision, Recall, PR-AUC and ROC-AUC
- Probability calibration
- SHAP-based explainability
- Prediction latency
- RAG retrieval quality
- LLM usage and cost tracking

## Project Status

Currently in the initial setup and data exploration phase.

**Note:** Dataset availability, SLA labels and feature availability will be verified before model development. Any simulated data or features will be explicitly identified.

## Future Goals

Build a complete, reproducible and deployable support ticket intelligence system.
