---
team: Waseet - وسيط
team-number: 5
mentor: Ahmed Al Kindi
type: project-note
tags:
  - engineer-with-ai
oneliner: Closed-loop chronic disease monitoring + referral orchestration platform connecting patients, clinicians, and specialists in one continuous care pathway.
---

## Project
**Name:** WaseetAI — وسيط.أي

**Idea type:** Platform / Mobile App

## Problem
Oman's primary healthcare system faces two structural failures that compound each other daily, with no existing system addressing both.

The Monitoring Gap - Operational Paralysis and Financial Drain:
Non-communicable diseases account for 80% of deaths in Oman [1], draining RO 1 billion annually from the economy [1] . The MoH STEPS Survey 2017 conducted across 9,053 households recorded diabetes prevalence at 15.7% among adults, with a further 11.8% in prediabetes, and raised blood pressure affecting 33% [2]. 
Continuous, automated remote monitoring systems remain absent or in early infancy at the PHC level. While Oman’s digital health strategy has connected over 65% of health institutions through centralized platforms such as Al-Shifa and PACS [3], these systems store patient data without actively monitoring it for signs of deterioration. Because PHC staff cannot realistically review hundreds of patient records every day, emerging health risks often go unnoticed until the next clinic visit, delaying intervention and increasing the likelihood of avoidable complications.

The Referral Gap - The "Black Box" of Fragmented Care:
 A retrospective review of 769,118 appointments at Royal Hospital, Muscat which is the country's main tertiary referral centre, found a missed appointment rate of 22.3%, ranging from 14% to 30.3% by clinic [4]. That rate rose to 23.8% post-COVID [5]. The most frequently cited patient-reported reasons were transportation difficulties (11.4%) and forgetting the appointment (6.8%) [6]. 
While Oman’s digital health infrastructure transitions toward national interoperability standards like HL7 FHIR [7], the underlying ecosystem remains a passive repository that lacks autonomous clinical context tracking. When a GP initiates an outpatient request, a critical care vacuum opens: the patient navigates specialized scheduling entirely unguided, specialists receive dense medical files without synthesized clinical trend summaries, and referring primary physicians receive zero closed-loop feedback post-consultation.

These are not separate problems. A patient who deteriorates between appointments becomes a referral. A patient discharged from a specialist needs follow-up care. The gap is the same: no system maintains continuity across the full care journey.

References:
[1] Oman Health Exhibition. (2025, February 16). NCDs cause 80% of deaths in Oman, cost RO1billion annually. https://omanhealthexpo.com/newfront/news/ncds-cause-80-of-deaths-in-oman-cost-ro1billion-annually
[2] Al-Mawali A, Al-Harrasi A, Jayapal SK, Morsi M, Pinto AD, Al-Shekaili W, Al-Kharusi H, Al-Balushi Z, Idikula J. Prevalence and risk factors of diabetes in a large community-based study in the Sultanate of Oman: STEPS survey 2017. BMC Endocr Disord. 2021 Mar 5;21(1):42. doi: 10.1186/s12902-020-00655-9. PMID: 33673840; PMCID: PMC7934365.
[3] Ministry of Health. (2026, February 22). Press statement. https://moh.gov.om/media/mfvdjcad/press-statement.pdf
[4] Alawadhi A., Palin V., van Staa T. (2021). Prevalence and factors associated with missed hospital appointments: a retrospective review of multiple clinics at Royal Hospital, Sultanate of Oman. BMJ Open, 11(8), e046596. DOI: 10.1136/bmjopen-2020-046596. PMID: 34408035. 
[5] Alawadhi A. et al. (2023). The impact of COVID-19 on missed hospital appointments at The Royal Hospital, Oman. BMC Health Services Research. DOI: 10.1186/s12913-023-10395-w. 
[6] Alawadhi A. et al. (2022). Investigating reasons for missing outpatient appointments at Royal Hospital, Oman. Health Science Reports, 5(1), e470. DOI: 10.1002/hsr2.470.
[7] HL7 International. (2023). HL7 FHIR Release 4B. hl7.org/fhir/R4B; Trifork. (n.d.). Connecting an entire nation’s healthcare data to improve care, safety, and financial control. https://trifork.com/?cases=connecting-an-entire-nations-healthcare-data-to-improve-care-safety-and-financial-control

## Solution
WaseetAI is a closed-loop agentic AI platform connecting chronic disease monitoring and specialist referral into one continuous care pathway, delivered through a single Flutter mobile application with role-based access for patients and clinicians, and a web-based analytics dashboard for health authorities.
The platform operates as two coordinated modules: RaabetCare, a chronic care monitoring system, and WaslReferral, a referral orchestration system. Both dynamically synchronize a unified patient care profile built from patient-reported logs, and clinician entries. 

WaseetAI is designed as a standalone continuity layer requiring no live EHR modifications, enabling rapid deployment without integration delays; it is architected to ingest standard health record formats and is prepared for future integration with Oman's Al-Shifa ecosystem through HL7 FHIR [1].

Agent architecture: WaseetAI deploys purpose-built agents using the OpenAI Agents SDK, which provides the handoff primitive -  the automated, structured transfer of patient context between specialist agents without human data re-entry [2]. Each agent operates with a single objective, accesses only the patient data and tools relevant to its task, and produces a structured output consumed by the next agent in the chain. All clinical escalation points enforce human-in-the-loop confirmation before any medical action proceeds, and every agent interaction is logged with a full backend execution trace.

RaabetCare agents: The Monitor Agent reviews the patient's adherence history to determine the optimal window for requesting readings, prompts via the patient app, validates submissions, executes follow-up sequences on missing responses, and flags abnormal values, adjusting its outreach strategy based on each patient's response patterns. The Trend & Risk Predictor Agent analyses the longitudinal reading trajectory against WHO/IDF clinical thresholds to assign a predictive 7-day deterioration risk tier, re-evaluating its output each time new data arrives. The Care Coordination & Triage Agent then evaluates the current patient status against defined escalation criteria, autonomously deciding whether standard monitoring continues, a clinician review is flagged, or referral escalation is initiated. And, on a confirmed red-tier flag, formats and routes a structured clinical alert to the clinician dashboard, pausing the pipeline until the clinician confirms.

WaslReferral agents: Upon clinician approval, the Cross-System Handoff & Referral Composer Agent which is the architectural differentiator, instantly parses the patient's full monitoring timeline, packages 90-day readings, adherence rates, active medications, and an AI-generated risk narrative, and transfers this structured context directly into WaslReferral, pre-populating a complete referral draft. No passive database or disconnected reminder tool can replicate this automated handoff. The Booking Agent then evaluates patient availability constraints, presents suitable specialist appointment options, manages rescheduling requests, and confirms calendar blocks. The Multi-Stage Reminder Agent sends notifications at T-7 days, T-48h, and T-24h, tracks confirmation responses, escalates its reminder strategy on non-response, and continuously quantifies residual no-show risk; structured reminder sequences reduce clinic no-show rates by up to 41% in comparable healthcare settings [3]. The Specialist Pre-Read Agent aggregates the referral document, multi-month tracking history, adherence score, and risk narrative, checks completeness, and generates a concise one-page clinical briefing delivered to the specialist before the consultation. The Feedback & Closure Agent captures the consultation outcome, updates the patient profile, notifies the referring clinician, and, for patients requiring ongoing monitoring, autonomously transitions them back into the RaabetCare workflow, formally closing or restarting the care loop.

Agent workflow: Monitor Agent → Trend & Risk Predictor Agent → Care Coordination & Triage Agent → Cross-System Handoff & Referral Composer Agent → Booking Agent → Multi-Stage Reminder Agent → Specialist Pre-Read Agent → Feedback & Closure Agent
Each agent advances the patient toward a defined clinical milestone while handing a structured data payload to the next, creating a continuous pathway from early deterioration detection through specialist intervention and back to primary care follow-up.

Applications: Patients submit readings, receive reminders, and track appointments through the patient view. Clinicians manage their panel, review risk alerts, initiate referrals, and record outcomes through the clinician view. Health authorities access a web-based analytics dashboard tracking referral completion rates, no-show trends, patient risk distribution, agent execution logs, and care pathway performance; a layer of systemic health data that does not currently exist at this granularity within Oman's primary healthcare system.

Primary Impact: By converting passive data into active agentic workflows, WaseetAI addresses Oman's RO 1 Billion annual NCD burden [4] by optimizing critical tertiary hospital capacity. Deployed at a single flagship facility like the Royal Hospital, mitigating the 22.3% (approx. 44,600 missed slots annually) baseline no-show rate [5] by even one-quarter reclaims over 11,000 lost specialist appointment slots annually, while simultaneously replacing costly emergency interventions with predictive, early-stage chronic monitoring.

References:
[1] HL7 International. (2023). HL7 FHIR Release 4B. hl7.org/fhir/R4B; Gazzarata R, Almeida J, Lindsköld L, Cangioli G, Gaeta E, Fico G, Chronaki CE. HL7 Fast Healthcare Interoperability Resources (HL7 FHIR) in digital healthcare ecosystems for chronic disease management: Scoping review. Int J Med Inform. 2024 Sep;189:105507. doi: 10.1016/j.ijmedinf.2024.105507. Epub 2024 Jun 4. PMID: 38870885.
[2] OpenAI. (2026). openai-agents-python (Version 0.17.4) [Computer software]. GitHub. https://github.com/openai/openai-agents-python
[3] Shadrack Ochieng Opon et al. The effect of patient reminders in reducing missed appointment in medical settings: a systematic review. PAMJ - One Health. 2020;2(9). 10.11604/pamj-oh.2020.2.9.21839
[4] Oman Health Exhibition. (2025, February 16). NCDs cause 80% of deaths in Oman, cost RO1billion annually. https://omanhealthexpo.com/newfront/news/ncds-cause-80-of-deaths-in-oman-cost-ro1billion-annually
[5] Alawadhi A., Palin V., van Staa T. (2021). Prevalence and factors associated with missed hospital appointments: a retrospective review of multiple clinics at Royal Hospital, Sultanate of Oman. BMJ Open, 11(8), e046596. DOI: 10.1136/bmjopen-2020-046596. PMID: 34408035.

## Technology
Agent orchestration: OpenAI Agents SDK (Python) - handoff primitive, built-in guardrails, human-in-the-loop gates, and end-to-end execution tracing.
Language model: Gemini 2.0 Flash via Google AI Studio (free tier) - strong multilingual and Arabic-language performance; natively supports multimodal input. Used across all agents for risk narrative generation, clinical summarisation, and referral composition, augmented with a curated Omani Arabic prompt library for all patient-facing content.
Backend: Python (FastAPI) - REST API server, agent orchestration layer, and referral workflow management.
Database, auth, and RBAC: Supabase (free tier) - PostgreSQL for patient records, adherence history, agent execution logs, and referral state; built-in authentication with row-level security for Patient and Clinician role separation.
Mobile application: Flutter - single codebase for Android and iOS, Patient and Clinician views via role-based access control, Arabic RTL layout throughout.
Hosting: Render (free tier) - FastAPI backend and agent orchestration APIs.
Analytics dashboard: Flutter Web - referral KPIs, no-show trends, patient risk distribution, and care pathway performance for health authorities.
Design: Figma - UI/UX for patient, clinician, and Ministry interfaces with Arabic RTL support.
Data: Simulated patient datasets mirroring Al-Shifa infrastructure parameters for development and demonstration; Oman Open Data Portal (opendata.gov.om) utilized to extract anonymized regional NCD prevalence statistics for risk-tier threshold calibration.

## Notes
