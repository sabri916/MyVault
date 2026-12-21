---
team: "Mihwar"
team-number: 7
mentor: "Ahmed Al Kindi"
type: project-note
tags: [engineer-with-ai]
oneliner: "Agentic platform connecting Omani job seekers, employers, and training providers to close the skills/Omanization gap autonomously."

---

## Project
**Name:** Mihwar — محور

**Idea type:** Platform

## Problem
Oman faces a structural workforce paradox: graduate unemployment stands at over 13%, while employers simultaneously report an inability to find qualified Omani candidates for open roles. This gap costs both individuals and the national economy.

At the same time, companies operating in Oman are legally required to meet Omanization quotas under Sultani Decree No. 53/2023 and Ministerial Decision No. 235/2022, yet many struggle to identify, recruit, and develop qualified Omani talent fast enough to stay compliant. Non-compliance risks penalties and restrictions on business activities.

The root causes are fragmented: job seekers do not know which skills to develop, training providers do not know what employers actually need, and employers have no efficient way to close their Omaniization gap proactively. Existing platforms address each of these problems in isolation. No solution connects all three sides into a single, intelligent system.

## Solution
Mihwar (محور) is an agentic AI platform that autonomously connects Omani job seekers, employers, and training providers. Closing the skills and Omanization gap without requiring users to manually navigate the process.

The platform is built on four specialized AI agents that operate independently and in coordination:

1. Skills Gap Agent: Analyzes a job seeker's CV and assessment responses, maps their current skills against real-time job market demand in Oman, and identifies the most high-ROI skills to develop without any manual input from the user.

2. Learning Path Agent: Automatically selects and sequences relevant micro-credential courses from partner institutions, builds a personalized study schedule around the user's availability, and tracks progress autonomously.

3. Job Match Agent: Monitors live job listings across Omani platforms, drafts tailored application materials, submits applications, and follows up. The user receives interview invitations without manually searching or applying.

4. Omanization Compliance Agent (employer-side): Monitors a company's current Omanization rate against legal requirements, detects compliance gaps before audit deadlines, proactively identifies the most qualified Omani candidates from the platform pool, and generates compliance reports for the Ministry of Labor.

What makes Mihwar genuinely agentic, not just AI-assisted, is that these agents act autonomously on behalf of users. A job seeker uploads their CV once; the agents assess, plan, apply, and iterate without the user driving each step. An employer connects their HR data once; the compliance agent monitors, alerts, and recommends without the HR team manually tracking quotas.

The solution is delivered as a bilingual (Arabic/English) mobile application on Android and iOS, directly aligned with Oman Vision 2040 goals of Omaniization, knowledge economy development, and economic diversification.

## Technology
AI & Agentic Framework: LangGraph (multi-agent orchestration), Claude API by Anthropic (LLM backbone for all agents), LangChain (tool use and RAG pipeline)

Mobile Application: React Native with Expo (single codebase for Android and iOS), NativeWind / Tailwind CSS (styling), Expo EAS Build (app store deployment)

Backend: Python FastAPI (REST API and WebSocket streaming), Celery (background agent task queue), Redis (task broker)

Database & Storage: PostgreSQL via Supabase (structured data and authentication), Chroma (vector database for skills embeddings), Supabase Storage (CV file storage), AWS S3 (document backup)

Cloud Infrastructure: AWS Middle East Bahrain region (me-south-1) for data residency compliance with Oman's Personal Data Protection Law (Royal Decree No. 6/2022)

Design: Google Stitch (UI/UX design), Figma (design system and handoff), supporting full Arabic RTL layout and bilingual interface

Push Notifications: Expo Push Notifications

DevOps: GitHub, Docker, GitHub Actions (CI/CD pipeline)

## Notes
