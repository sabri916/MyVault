---
team: "Nawat"
team-number: 4
mentor: "Sabri Al Kharusi"
type: project-note
tags: [engineer-with-ai]
oneliner: "Autonomous physical service robot that takes a natural-language goal (e.g. 'greet visitor and guide to exhibit') and independently plans and executes the real-world action sequence."

---

## Project
**Name:** Nawat

**Idea type:** Hardware (Robotics)

## Problem
Service environments like hospitals, museums, and hospitality venues face a structural labor shortage: staff spend hours on repetitive physical tasks, guiding visitors, delivering items, answering the same questions, and escorting people between points. Existing service robots are rigid; each is pre-programmed for a single task, cannot handle an unscripted request, and needs a human to re-program it for anything new. The real gap is not more automation; it is a system that can understand a goal stated in plain language and work out how to accomplish it on its own.

## Solution
Nawat is an autonomous service robot built around an Agentic AI core. Unlike a conventional AI assistant that simply answers when prompted, Nawat is given a goal in natural language (Arabic or English) and independently plans and carries out the sequence of real-world actions needed to achieve it, deciding what to do, in what order, and adapting as the situation changes.
For example, a user can ask Nawat to "welcome the visitor at the entrance and take them to the exhibit." Nawat forms its own plan: locate the entrance, navigate there, greet the visitor appropriately, then guide them to the destination, with no human scripting any of those steps.
What makes this agentic rather than reactive: it decomposes a high-level goal into a multi-step plan on its own; it decides and sequences the actions toward that goal; it acts in the physical world through autonomous multi-point navigation, not just on a screen; it adapts when conditions change instead of stopping to wait for instructions; and it produces the right response for each moment, speaking, showing information, or presenting a tailored on-screen interface, based on what the task requires.
This is embodied Agentic AI: the intelligence is not confined to a chat window — it has a body, so its decisions become physical actions. That embodiment is precisely why agentic AI is critical in robotics: a robot that only executes fixed commands is a machine, while an agent that autonomously pursues goals in the real world becomes genuinely useful in a live service setting.

## Technology
ROS 2 and Nav2 for autonomous navigation; LiDAR-based SLAM with multi-sensor fusion for mapping and ±10 cm localization; an LLM-based agentic task orchestrator for natural-language goal planning and decision-making (Arabic & English); MQTT for cloud connectivity and live remote monitoring; embedded controllers (ESP32) for hardware subsystems; AI-assisted UI/UX for the on-board interface,  OpenAI Agents SDK, Gemini agents (Gemini 3.5 flash, Antigraviti agent, Gemini 3.1 flash live).  LLM-based task orchestrator using a planner–executor architecture and the ReAct (reason–act–observe) loop, with tool/function calling so the agent triggers real-world actions (navigation, perception, speech, on-screen UI)

## Notes
- Robots does one thing
- Long horizon orchestrator
- Complete design and build the robot
- Problems trying to solve: 
	- Labour intensive tasks
- They're problem is not clear
- They seem to be quite capable to do this

### To Spreadsheet
- Problem: Current commercial robots do one things (reception, moving specific types of goods)
- Solution: Build a robot that is backed by multi agents that are able to solve solutions that it has never built before. The robot should be able to do "everything"
- To build: They are going to build a robot that movs on wheels with a screen for a face and a camera. The robot would not have an arm, but would have a tray in which items can be placed onto
- Skills: The team seems have the skills to actually build a robot by putting together off the shelf parts.
- Concerns: The claim is a robot that does "everything". The robot is definitely not going to be able to do everything especially with no arms. The team was asked to focus on a range of use cases. They would need to validate the design of the robot with potential customers. The team needs to be able to "package" their robot into an enticing product
