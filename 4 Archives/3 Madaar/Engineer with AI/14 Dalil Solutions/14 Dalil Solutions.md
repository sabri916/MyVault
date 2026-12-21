---
team: "Dalil Solutions"
team-number: 14
mentor: "Sabri Al Kharusi"
type: project-note
tags: [engineer-with-ai]
oneliner: "Arabic-language government guidance agent that diagnoses the right service, builds a personal document checklist, verifies uploads, and tracks the request end-to-end."

---

## Project
**Name:** دليل: وكيل ذكاء اصطناعي لإرشاد المواطن خلال الخدمات الحكومية الرقمية

**Idea type:** Platform

## Problem
رغم التقدّم الكبير الذي حققته سلطنة عُمان في التحول الرقمي عبر منصات مثل "سهل" و"نجاح"، لا يزال كثير من المواطنين والمقيمين وأصحاب المشاريع الصغيرة يواجهون صعوبة في معرفة الخدمة المناسبة لاحتياجهم، والمستندات المطلوبة بدقة، والترتيب الصحيح للإجراءات. ينتج عن ذلك مراجعات متكررة للجهات الحكومية، وتأخّر في إنجاز المعاملات، وضغط إضافي على مراكز خدمة العملاء — وهي فجوة تُبطئ تحقيق المستهدف الوطني لرفع كفاءة الخدمات الرقمية ورضا المستفيدين ضمن رؤية عُمان 2040.

## Solution
نقترح "دليل"، وكيل ذكاء اصطناعي (Agentic AI) يعمل باللغة العربية ويُرشد المستخدم خلال أي إجراء حكومي من البداية حتى الإنجاز. وعلى عكس روبوتات المحادثة التقليدية التي تكتفي بالرد على الأسئلة، يتميّز "دليل" بالاستقلالية والمبادرة: يطرح أسئلة تشخيصية لتحديد الخدمة المناسبة، يُنشئ قائمة تحقّق شخصية بالمستندات، يقرأ الوثائق المرفوعة ويتحقق من اكتمالها، يُرشد المستخدم خطوة بخطوة، ويتابع حالة الطلب مع تذكيره بالمواعيد. ينفّذ الوكيل سلسلة قرارات متعددة الخطوات (يسأل ← يُحلّل ← يُخطّط ← يُنفّذ ← يتابع) دون تدخّل بشري مستمر. وقد صُمّم "دليل" ليتكامل مستقبلاً مع المنظومة الوطنية للخدمات الرقمية ومبادرات مثل Oman GPT، بما يجعله امتداداً طبيعياً للبنية الحكومية القائمة لا بديلاً عنها.

## Technology
إطار الوكيل: LangGraph لبناء منطق الوكيل متعدد الخطوات. نموذج اللغة: Opus 4.8 أو نموذج عربي مثل Oman GPT لمعالجة اللغة العربية. قاعدة المعرفة: تقنية RAG (التوليد المعزّز بالاسترجاع) على وثائق الخدمات الحكومية مع قاعدة متجهات Chroma. قراءة المستندات: OCR عبر Tesseract أو Google Vision للتحقق من اكتمال الوثائق. الواجهة الخلفية: Python مع FastAPI. الواجهة الأمامية: React Native (تطبيق جوال) أو React (ويب). قاعدة البيانات: Supabase. التصميم: Figma لتصميم تجربة وواجهة المستخدم.

## Notes
- gov.om that does it for
- No idea about integration 
- Does not seem to have 

- Problem: Government services can be difficult to complete especially when people do not know what needed and what service to complete.
- Solution: A chatbot that guides the users on how to complete government services with questions and answers.
- To build: The simple solution above.
- Skills: I only met one team member as other have left. I got the feeling that they are weak. 
- Concerns: This solution might be a bit too simple given it's a question/answer system. I have suggested that they could complete government services on behalf of users through a chrome extension or maybe focus on completing services of governmental entities (paying bills, online shopping, etc.)