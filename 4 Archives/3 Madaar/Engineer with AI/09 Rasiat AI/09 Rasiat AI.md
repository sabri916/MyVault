---
team: "Rasiat AI"
team-number: 9
mentor: "Aseel Al Rawahi"
type: project-note
tags: [engineer-with-ai]
oneliner: "Multi-agent platform that autonomously verifies property listings (ownership, images, pricing) and issues real-time bilingual fraud alerts for Oman's real estate market."

---

## Project
**Name:** An AI-powered real estate fraud detection and listing certification platform built for Oman&#39;s property market.

**Idea type:** Platform

## Problem
Oman&#39;s real estate market has no automated system to detect or prevent property
fraud. Every day, citizens searching for homes or rentals are exposed to:
▸ Stolen property images recycled in fake listings
▸ Prices artificially inflated or manipulated far beyond market value
▸ Transactions conducted by unlicensed or expired brokers
▸ The same property listed or sold to multiple parties simultaneously
There is currently no bridge between Oman&#39;s Land Registry, Ministry of Commerce,
and Ministry of Housing — meaning a fraudulent listing can remain active for weeks
before any action is taken. Globally, this is a solved problem: similar AI systems prevent
billions in fraud losses annually. In Oman, the gap is wide open.

## Solution
"Aman Al-Aqar" (أمان العقار) is an advanced multi-agent AI platform designed to autonomously validate property listings from end-to-end and deliver real-time, bilingual fraud alerts to consumers. The platform's architecture relies on four specialized, autonomous agents working in tandem: the Verifier Agent cross-checks data by querying ownership records, verifying broker licenses, and referencing listing details against government sources; the Image Agent handles visual forensics by utilizing reverse image search, EXIF metadata analysis, and Deep Neural Network (DNN) tampering detection to identify stolen or manipulated photos; the Pricing Agent focuses on anomaly detection, applying Isolation Forest and regional Z-score analysis to flag prices that significantly deviate from market norms; and finally, the Explainer Agent leverages an Arabic-capable Large Language Model (LLM) to synthesize all findings into a plain-language summary. Ultimately, this seamless process provides user-facing outputs that include a real-time fraud probability score (0–100%) with a confidence level, alongside a clear explanation in both Arabic and English detailing exactly why a listing was flagged.

## Technology
AI & Machine Learning:
Python (primary language) — scikit-learn, XGBoost for anomaly detection models
PyTorch / TensorFlow — DNN-based image tampering detection
OpenAI GPT-4o or AraBERT / AraGPT2 — Arabic-capable LLM for Explainer Agent
LangChain — multi-agent orchestration framework connecting all four AI agents
FAISS — vector similarity search for image reverse-lookup

Data & APIs:
BeautifulSoup / Scrapy — web scraping of Omani property listing platforms
Google Reverse Image Search API / TinEye API — stolen image detection
ExifTool — image metadata extraction (EXIF analysis)
REST APIs — integration interfaces for government registry data (Phase 2)
Infrastructure & Deployment:
AWS / Microsoft Azure — cloud compute and model hosting
PostgreSQL — structured storage for listings, scores, and audit logs
Docker — containerised deployment for reproducibility
FastAPI — backend API serving fraud scores to the front end

Front End & Design:
React.js — consumer-facing web application with RTL Arabic support
Streamlit — rapid prototype demo dashboard for competition phase
Figma — UI/UX design and prototyping (bilingual Arabic/English interface)
Research & Evaluation:
SHAP (SHapley Additive exPlanations) — model explainability and fairness auditing
Jupyter Notebooks — experimentation and reproducible research pipeline
GitHub — version control and open-source benchmark dataset release

## Notes
