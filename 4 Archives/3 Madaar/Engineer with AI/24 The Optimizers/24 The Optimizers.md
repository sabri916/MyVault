---
team: "The Optimizers"
team-number: 24
mentor: "Sabri Al Kharusi"
type: project-note
tags: [engineer-with-ai]
oneliner: "Executive assistant agent for small factories that ingests Excel/operational data and proposes concrete next actions to factory managers."

---

## Project
**Name:** Qarar AI CEO – مساعد تنفيذي ذكي لاتخاذ القرار في المصانع

**Idea type:** Software / Dashboard

## Problem
تعاني المصانع الصغيرة والمتوسطة من تشتت البيانات التشغيلية بين ملفات Excel ورسائل WhatsApp والإيميل والتقارير المتأخرة. هذا يجعل مدير المصنع لا يرى الصورة الكاملة في الوقت المناسب، وغالبًا لا يكتشف المشكلة إلا بعد حدوث خسارة أو تأخير في الإنتاج أو نقص في المواد.

المشكلة الأساسية أن القرارات اليومية في المصنع تعتمد كثيرًا على الخبرة والمتابعة اليدوية، وليس على تحليل فوري للبيانات. هذا يؤدي إلى قرارات بطيئة، تأخر في الطلبات، ضعف في إدارة المخزون، ضغط على خطوط الإنتاج، وزيادة في الهدر والتكلفة التشغيلية.

## Solution
نقترح تطوير AI CEO، وهو مساعد تنفيذي ذكي للمصانع يعتمد على الذكاء الاصطناعي الوكيل لمساعدة الإدارة في فهم بيانات المصنع وتحويلها إلى قرارات عملية جاهزة للتنفيذ.

بدل أن يقوم المدير بجمع البيانات يدويًا من Excel والرسائل والتقارير، يقوم النظام بجمع البيانات أو استقبالها من ملف Excel، ثم تحليلها تلقائيًا لاكتشاف المشاكل، فهم أسبابها، واقتراح الإجراء التالي.

في نسخة MVP الحالية، يمكن للمستخدم رفع ملف Excel يحتوي بيانات المصنع أو توليد بيانات مصنع افتراضية للتجربة، ثم الضغط على Analyze. بعدها يقوم النظام بعرض المشاكل مثل تأخر طلب معين أو نقص مادة خام خلال أيام قادمة، ثم يعرض التحليل مثل ضغط خط الإنتاج أو تأخر مورد معين، ثم يقدم توصيات واضحة مثل شراء مادة إضافية، إعادة توزيع العمال، أو مراجعة المورد.

قوة المشروع أنه لا يكتفي بعرض البيانات مثل Dashboard تقليدي، بل يعمل كوكيل ذكي يراقب البيانات، يكتشف المشكلة، يحلل السبب، يقترح القرار، ويعرض الخطوة التالية للإدارة.

## Technology
سنستخدم ChatGPT / OpenAI API كعقل تحليلي للنظام، بحيث يقوم بقراءة بيانات المصنع من Excel أو CSV، اكتشاف المشاكل، تحليل الأسباب، واقتراح قرارات تنفيذية واضحة. سيتم بناء لوحة التحكم باستخدام React أو Next.js، مع Backend باستخدام Node.js أو Python FastAPI، وقاعدة بيانات مثل PostgreSQL أو MySQL لحفظ التحليلات. كما سنستخدم Python أو JavaScript لمعالجة البيانات، وGitHub لإدارة الكود، وDocker للتشغيل، وAPIs لربط النظام مستقبلًا مع WhatsApp Business API أو البريد الإلكتروني أو أنظمة ERP.

## Notes
### Problem
- Lots of companies who work with Excel and whatapp but no information that is centralised
- 

### Solution 
- AI agent that connects to the manufacturing. 
- Connects the data
### What are you going to build
- They will build everything
- They seems to be able to naiive about having this as a solution. 

- How are they are going to package it? 
- Camera AI 

### Spreadsheets
- Problem: Immature companies have their information spread out in spreadsheets, WhatsApp messages, individual PDFs  and emails. They are unable to gather this information to support in their decision making.
- Solution: A chatbot that is able to answer questions about your organisation. The agent would be given context about all of your organisation's information for it to be able to do so.
- To build: The above solution applied on a doors manufacturing company.
- Skills: They seems to be quite confident and they have already starting applying the idea on an existing business. There is some concern on their ability to package the solution into a neat scalable product.
- Concerns: The software could be quite broad. I have asked them to focus on only manufacturing companies with specific use case for the competition. Making data available to the Agents is another concern, they might be able to do it in their pilot, but I don't see how they will achieve the same easily with new companies as customers. They also need to think about how they are going to distribute their solution and "integrate" it with customer data