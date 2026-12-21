---
team: AmanAI — منصة وكلاء ذكية لإدارة الأزمات والكوارث في عمان
team-number: 12
mentor: Sabri Al Kharusi
type: project-note
tags:
  - engineer-with-ai
oneliner: Multi-agent disaster/crisis response platform that verifies reports, assesses severity, and dispatches alerts during floods, storms, and accidents.
---

## Project
**Name:** AmanAI — منصة وكلاء ذكية لإدارة الأزمات والكوارث في عمان

**Idea type:** Platform / System

## Problem
يعاني الأفراد والجهات المختصة أثناء الأزمات والكوارث الطبيعية من بطء الاستجابة، وتشتت المعلومات، وصعوبة التحقق من البلاغات وتحديد أولويات الحالات الحرجة. كما أن الاعتماد على التدخل البشري الكامل يؤدي إلى تأخر اتخاذ القرار، خاصة أثناء الأمطار الغزيرة، الفيضانات، الحوادث، أو إغلاق الطرق. يهدف مشروعنا إلى تحسين سرعة الاستجابة، وتقليل الفوضى، وتوفير نظام ذكي قادر على تحليل البلاغات وإدارة الحالات بشكل فوري وفعّال.

## Solution
نقترح تطوير منصة ذكية متعددة الوكلاء (Multi-Agent AI System) لإدارة الأزمات والاستجابة للطوارئ بشكل ذكي وآلي. يعتمد النظام على مجموعة من وكلاء الذكاء الاصطناعي المستقلين (AI Agents)، حيث يكون لكل وكيل مهمة محددة ويتعاون مع الوكلاء الآخرين لاتخاذ قرارات وتنفيذ إجراءات تلقائيًا.

على سبيل المثال:

وكيل لاستقبال البلاغات وتحليل النصوص أو الصور.
وكيل للتحقق من صحة المعلومات باستخدام الخرائط وبيانات الطقس والبلاغات المشابهة.
وكيل لتقييم مستوى الخطورة وتحديد الأولويات.
وكيل لإرسال التنبيهات والإشعارات للجهات المختصة والمستخدمين القريبين.
وكيل للتنبؤ بالمناطق الأكثر خطورة باستخدام تحليل البيانات.

سيتم توظيف مفهوم Agentic AI من خلال تمكين الوكلاء من التفكير واتخاذ القرار والتنسيق فيما بينهم وتنفيذ الإجراءات تلقائيًا دون تدخل بشري مباشر، مما يساهم في تسريع الاستجابة وتحسين إدارة الأزمات.

## Technology
Python
JavaScript / TypeScript
React / Next.js
FastAPI
PostgreSQL أو Firebase
OpenAI API
CrewAI أو LangChain لبناء الـ AI Agents
Google Maps API
Weather APIs
WebSockets للتحديثات الفورية
Figma لتصميم واجهات المستخدم UI/UX
GitHub لإدارة المشروع والتعاون بين أعضاء الفريق
Docker وCloud Services لنشر وتشغيل النظام

## Notes
- Wadi - connected to weather 
- Reported data 
- Backend/Fronted, for light ai skills 
- Skills level low in AI
- False reports risk 

### To Spreadsheet
- Problem: During natural disasters and fire/traffic accidents, response time could be improved. There is also a concern of false reporting. 
- Solution: Built a system that can be used by response teams (Police, Ambulance, Fire Brigade) to receive and predict accidents and natural disasters. This is going to be achieved using multiple agents that are going to do various tasks including receiving reports, predictions, disinformation detection.
- To build: The team are going to build all of the above and would like to integrate with weather data providers and detailed rainfall data (from ROP or Fire Brigade?). This is obviously a bit much so the team were advised to focus a lot a slide, for example predicting flooding roads from rainfall.
- Skills: The team have frontend and backend developers, but their AI skills are weak. They do not seem to know what their way around how to build an agentic system.
- Concerns: Idea is way too broad. AI skills of the steam needs strengthening