---
team: "Itqan"
team-number: 8
mentor: "Ahmed Al Kindi"
type: project-note
tags: [engineer-with-ai]
oneliner: "Four-agent system that parses Arabic transcripts/CVs, tracks market demand, identifies skill gaps, and auto-generates personalized upskilling plans for graduates."

---

## Project
**Name:** Itqan — Autonomous Graduate-to-Labor Market Skills Translation Engine

**Idea type:** Platform / System

## Problem
Around 55,000 Omani graduates enter the workforce each year, yet employers consistently report a skills mismatch between university output and private sector needs. There is no autonomous system that reads a graduate's Arabic transcript, identifies their competencies, maps them to market demand, and recommends a personalized upskilling path — leaving both graduates and employers navigating the gap manually.

## Solution
Itqan uses four agents: Agent A (Transcript Analyst) parses Arabic university transcripts and CVs using Oman GPT to extract skills and competencies; Agent B (Market Demand Agent) continuously monitors private sector job postings to identify in-demand skills per sector; Agent C (Gap Identifier) cross-references each graduate's profile against market demand and Omanization quota requirements; Agent D (Pathway Planner) autonomously generates a personalized upskilling plan with courses from Makeen, Misk Academy, and Coursera, and drafts employer subsidy applications where eligible.

## Technology
Python, LangGraph, Oman GPT API for Arabic NLP, Ministry of Manpower job portal API, NCSI labor data, Makeen/Coursera course catalog integration, FastAPI, Streamlit graduate dashboard.

## Notes
