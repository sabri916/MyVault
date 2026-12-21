---
team: "FortiAI"
team-number: 21
mentor: "Sabri Al Kharusi"
type: project-note
tags: [engineer-with-ai]
oneliner: "Autonomous cybersecurity agent that detects threats from logs and independently executes response actions like blocking IPs or isolating systems."

---

## Project
**Name:** FortiAI – Smart AI-Powered Cybersecurity Response Tool

**Idea type:** Software / SOC platform

## Problem
Cyberattacks today are growing rapidly in both frequency and complexity, which puts significant pressure on security teams. These teams are often overwhelmed by massive volumes of alerts and logs, making it difficult to detect and respond to threats efficiently.

Most existing solutions still rely heavily on manual analysis. This leads to slow response times, increases the chances of human error, and allows attacks to cause more damage before being contained. In fact, studies show that organizations can take over 200 days just to detect a breach, followed by additional weeks to respond.

The key challenges include slow detection-to-response cycles, error-prone manual processes, and a lack of intelligent decision-making in current SOAR systems. Our project addresses this gap by introducing a smarter, faster, and more adaptive approach to cybersecurity response.

## Solution
FortiAI proposes an intelligent, automated cybersecurity response system that operates immediately after a cyberattack is detected. The system analyzes logs, identifies the type of threat, and executes appropriate response actions such as blocking malicious IPs, disabling compromised accounts, or isolating affected systems.

Agentic AI plays a central role in this solution. Instead of simply following predefined rules, the AI acts as an autonomous decision-maker (agent) that can analyze situations, choose the best response, and continuously learn from past incidents. This allows the system to adapt to new and evolving threats over time.

By combining automation with Agentic AI, FortiAI not only speeds up response time but also improves accuracy, reduces human intervention, and enables smarter, context-aware decision-making in cybersecurity operations.

## Technology
To build FortiAI, we plan to use a combination of modern technologies and tools, including:

Programming Languages: Python (for backend and AI models), JavaScript (for frontend development)
AI & Machine Learning Frameworks: TensorFlow or PyTorch for building intelligent models
SOAR Framework: To automate and orchestrate security workflows
Log Analysis Tools: ELK Stack (Elasticsearch, Logstash, Kibana) for processing and visualizing logs
APIs: Integration with security tools (e.g., firewall APIs, cloud services, SIEM systems)
Database: MySQL or MongoDB for storing logs and incident data
Frontend Tools: HTML, CSS, JavaScript, and optionally React for building the dashboard UI
Design Tools: Figma or Canva for creating UI/UX mockups

These technologies will work together to create a scalable, intelligent, and user-friendly cybersecurity platform.

## Notes
- Without any human intervention 
- They're not savvy in security. 
## To Spreadsheet
- Problem: Analysing security logs to detect breaches are time consuming
- Solution: A suite of agents would continuously analyse logs and autonomously fix any security issues.
- To build: The solution above.
- Skills: On the lower side. None of the team members are specialised in security so they could not answer me on exactly which logs they are going to analyse. 
- Concerns: Logs are usually massive, this means that agents are going to have to burn a massive amounts of token credits to analyse security risks. The team does not know who agents are going to interact with existing security tools to fix issues. The team were advised to focus on the logs of a security tool. 