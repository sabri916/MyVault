---
team: "Mawrid |  مَورِد"
team-number: 17
mentor: "Ahmed Al Kindi"
type: project-note
tags: [engineer-with-ai]
oneliner: "Coordinator-agent-led research platform for Arabic researchers that delegates manuscript digitization, reference verification, and literature comparison to specialist agents."

---

## Project
**Name:** Mawrid |  مَورِد

**Idea type:** Platform / Research Tool

## Problem
Researchers, particularly Arabic-speaking researchers, spend a significant amount of time on repetitive and time-consuming tasks such as digitizing historical manuscripts, verifying references, comparing literature, checking research feasibility, identifying contradictions across sources, and formatting papers according to journal requirements. Existing AI research tools are often designed primarily for English content, provide limited support for Arabic academic workflows, and may generate unsupported answers without clear source attribution.

In addition, researchers working with sensitive data face privacy, compliance, and data sovereignty concerns, especially when research documents must remain within institutional or national boundaries. There is a need for a trusted research assistant that supports Arabic scholarship while maintaining transparency, privacy, and compliance with local regulations.

## Solution
Mawrid is an AI-powered research platform designed specifically for Arabic researchers. It operates as a coordinated team of specialized AI agents that automate the repetitive aspects of the research workflow while keeping the researcher in full control of all academic decisions.

A central Coordinator Agent receives the researcher's request, decomposes it into tasks, and delegates those tasks to specialized agents:

Manuscript Agent: Converts scanned or photographed Arabic manuscripts into clean, editable documents.
Citation Agent: Verifies references, checks source authenticity, and maintains citation consistency.
Comparison Agent: Analyzes multiple papers and highlights agreements, differences, and trends.
Contradiction Agent: Detects conflicting claims within or across research papers and presents them for researcher review.
Feasibility Agent: Evaluates whether a research proposal can be realistically implemented in a specific country, considering local regulations, ethics approvals, funding opportunities, grants, and compliance requirements.
Language & Formatting Agent: Improves Arabic academic writing quality and formats manuscripts according to target journal standards.

Researchers create a workspace containing selected papers and documents. Mawrid answers only from the chosen sources, provides exact source and page references, and explicitly states when information is unavailable rather than generating unsupported responses.

The platform also incorporates privacy-by-design principles through multiple deployment options:

Public Mode for published research using leading global AI models.
Sovereign Mode hosted within Oman for sensitive research.
Self-Hosted Mode running entirely on institutional infrastructure for highly confidential projects.

## Technology
Programming & Backend

Python
FastAPI
PostgreSQL
CormaDB
Docker & Kubernetes

Agentic AI Frameworks

LangGraph
LangChain

Large Language Models

- Testing through OpenAi api
-then deploying with Ollama or Vllm Locally open models(Qwen,Gemma)

Retrieval & Knowledge Systems

Retrieval-Augmented Generation (RAG)
Vector databases (Faiss or ChromaDB)
Semantic search and document indexing(sentence transformers))

Document Processing

OCR for Arabic manuscripts using Tesseract, PaddleOCR, and vision-language models
PDF and document parsing tools
Citation extraction and validation pipelines

Frontend & User Experience

React / Next.js
Tailwind CSS
Arabic-first responsive interface

Security & Privacy

End-to-end encryption
Role-based access control
Omani Personal Data Protection Law (PDPL) compliance
Sovereign and self-hosted deployment options

Infrastructure
open ai api (testing period)
Cloud deployment within Oman (Otech,Datamount)-deployment
On-premise institutional deployment(Local servers)-future
API integrations for academic databases, journals, and funding sources (Thakret Oman, Open data government)

## Notes
