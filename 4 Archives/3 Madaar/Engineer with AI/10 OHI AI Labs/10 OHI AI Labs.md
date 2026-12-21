---
team: "OHI AI Labs"
team-number: 10
mentor: "Aseel Al Rawahi"
type: project-note
tags: [engineer-with-ai]
oneliner: "Bilingual farm advisory app where specialized AI agents (irrigation, pests, disease, weather) monitor sensor/photo data and coordinate recommendations."

---

## Project
**Name:** MaAI Mind by OHI AI Labs

**Idea type:** Mobile App

## Problem
Farmers make dozens of consequential decisions every day, usually under time pressure and with incomplete information. Irrigation, pests, disease, fertiliser and weather all have to be managed at once — yet the tools most growers have today only go halfway. A sensor reports that the soil is dry. An app flags that a leaf looks diseased. What almost none of them do is help the farmer decide what to actually do about it, or take any of the routine work off their hands. The grower is left to interpret the data, weigh the trade-offs and carry out every task personally — often with no agronomist within reach.

The same limitation appears in current research on agentic AI in agriculture. Much of the published work concentrates on the detection layer — identifying a problem from an image or a sensor reading — while the harder steps of coordinated reasoning and autonomous action receive far less attention. MaAI Mind is positioned squarely in that space: not just detecting conditions, but reasoning across them and acting on the routine ones.

The cost of the gap is real. Decisions get made late. Water and chemicals are over-applied, or applied in the wrong place. Yields suffer and avoidable environmental damage follows. Smallholders carry the heaviest burden, typically working with patchy connectivity and no expert on call. In Oman, where water is scarce and agriculture is a national priority under Vision 2040, closing this gap matters beyond any single farm.

## Solution
MaAI Mind is a mobile app — built for both Android and iPhone, with a fully bilingual Arabic and English interface — that puts a small team of AI agents to work on the farm. Each agent owns one area: irrigation, nutrients, pests, disease and weather. They monitor incoming data, a mix of sensor readings and photos the farmer takes in the field, interpret what it means, and respond with a clear recommendation and a plain-language reason.

A coordinator agent that resolves conflicts
Because real farm decisions overlap, a coordinator agent sits above the others to settle disagreements. If the disease agent wants to spray but the weather agent expects rain that would wash the treatment straight off, the coordinator holds the spray until the rain passes. This layer of judgement — reasoning across competing signals rather than reacting to one at a time — is the part most existing tools skip, and it is where the agentic design earns its place.

Agents that act, within the farmer’s limits
The agents do more than advise — they can act, strictly within boundaries the farmer sets. Routine, low-risk jobs, such as a short watering cycle when soil moisture drops below a set point, run automatically and notify the farmer afterwards. Anything with real consequences, such as applying chemicals, is held for the farmer to approve with a single tap. The agents keep working when the app is closed: they revisit a decision they parked earlier and send a notification once conditions change. Every action is logged with the reasoning behind it, giving the farmer a history to review and helping the system improve over time. The farmer stays in charge of the calls that matter while the routine work is handled for them.

What the farmer gains
The benefit is not only environmental. By optimising irrigation, MaAI Mind reduces water and input use — the resource savings that matter most in Oman. Just as importantly, it gives the farmer back their time and effort: the constant monitoring, interpreting and manual follow-up that fills a grower’s day is absorbed by the agents, so the farmer can focus on the decisions that genuinely need a human.

Demonstration
To make these benefits tangible, MaAI Mind will be shown through a working demonstration built on representative data covering different crops and farm sizes. The demo will quantify the savings the system delivers — including water saved and the reduction in the farmer’s monitoring and manual workload — so the value is shown in concrete terms rather than described in the abstract.

## Technology
The stack is built on open-source components and designed to run either in the cloud or on local / edge hardware, since farm connectivity is often unreliable and some users will want their data kept on site. The same containerised system can therefore run fully on-premise or in the cloud without change. For the challenge phase we expect to deploy on Microsoft Azure, and we will confirm the final platform and tools based on what the organising team makes available — we are equally happy to adopt an alternative stack if one is provided.
Mobile app (Android + iOS)
•	Flutter — a single codebase for both app stores, with strong camera and offline support, and full right-to-left layout for the Arabic interface.
AI agents — the reasoning core
•	LangGraph — orchestrates the specialised agents (irrigation, nutrients, pests, disease, weather) and the coordinator that resolves conflicts between them.
•	Qwen3 (open-weight LLM) for cloud-based reasoning, with Phi-4-mini running on the device for offline use via LiteRT-LM.
Crop detection from photos
•	EfficientNet / MobileNet models trained on open plant-disease datasets (PlantVillage, PlantDoc, PlantWild), exported to ONNX and TensorFlow Lite so they run directly on the phone.
Backend and data
•	FastAPI for the backend services.
•	PostgreSQL (with TimescaleDB for sensor data); SQLite on the device with offline sync via PowerSync.
•	MQTT (Eclipse Mosquitto) for sensor input.
Privacy-preserving learning
•	Flower for federated learning, so models improve across farms without raw data ever leaving the device.
Deployment
•	Docker containers with Kubernetes / K3s and ONNX Runtime, letting the identical system run in the cloud or fully on-premise.

## Notes
