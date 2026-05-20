# AI Dev Toolkit AR

صندوق أدوات عربي عملي يحتوي أدوات، Prompts، Rules، Skills، Checklists، Templates، وأمثلة جاهزة تساعد المطورين على استخدام AI Coding Agents بطريقة أكثر أمانا واحترافية.

هذا المستودع ليس دورة نظرية، بل صندوق أدوات عملي يحتوي ملفات جاهزة تنسخها وتستخدمها مباشرة مع وكلاء الذكاء الصناعي.

معظم الملفات مصممة لتكون Copy/Paste مباشرة داخل ChatGPT أو Codex أو Cursor أو Cline أو OpenCode أو Gemini CLI.

## لمن هذا المستودع؟

| الفئة | كيف يساعدك؟ |
|---|---|
| المطورون | Prompts وقواعد Agent لتقليل الأخطاء وتحسين جودة التعديلات. |
| الطلاب | طريقة منظمة لفهم المشاريع، تصحيح الأخطاء، وتوثيق العمل. |
| المستقلون | قوالب جاهزة لتحويل طلبات العملاء إلى مهام واضحة قابلة للتنفيذ. |
| أصحاب المشاريع | Checklists لمراجعة التغييرات قبل النشر وتقليل المخاطر. |

## لماذا يوجد هذا المستودع؟

استخدام AI Coding Agents بدون سياق واضح قد يؤدي إلى تغييرات كبيرة، حذف وظائف، أو حلول سطحية. هذا المستودع يعطيك ملفات بسيطة تساعدك على:

- شرح المشروع للوكيل قبل أن يعدل.
- تحديد النطاق بوضوح.
- منع التعديلات غير المطلوبة.
- مراجعة نتائج الذكاء الصناعي قبل الدمج أو النشر.
- استخدام Prompts جاهزة لمهام شائعة.

## ماذا ستجد هنا؟

- [روابط أدوات AI وDeveloper Tools مجانية أو ذات خطط مجانية منتقاة بعناية](tools/free-ai-tools.md).
- مكتبة Prompts عالية الطلب.
- قواعد جاهزة لـ Cursor وCline وCodex وOpenCode.
- Skills/Workflows قابلة للنسخ.
- Checklists قبل وبعد استخدام AI Agents.
- أمثلة Bad vs Good Prompts.
- Templates للمهام، الأخطاء، الميزات، وتقارير النهاية.

## ابدأ من هنا

إذا كنت جديدا في استخدام AI Coding Agents، ابدأ بهذا الترتيب:

1. اقرأ [Checklist قبل استخدام AI Agent](checklists/before-using-ai-agent.md).
2. انسخ [AI Task Card](templates/ai-task-card.md).
3. استخدم [Safe Coding Prompts](prompts/safe-coding-prompts.md).
4. راجع الناتج عبر [Review AI Changes](checklists/review-ai-changes.md).
5. إذا كنت تريد أدوات مجانية موصى بها، اقرأ [recommended-agents](recommended-agents/README.md).

## البداية السريعة

1. اقرأ [قواعد استخدام وكلاء AI](rules/README.md).
2. انسخ [AGENTS.md العام](rules/AGENTS.md) إلى مشروعك وعدله حسب التقنية المستخدمة.
3. اختر Prompt مناسب من [مكتبة Prompts](prompts/README.md).
4. قبل تشغيل الوكيل، املأ [AI Task Card](templates/ai-task-card.md).
5. بعد التعديلات، استخدم [Checklist مراجعة تغييرات AI](checklists/review-ai-changes.md).

## توصيات شخصية للأدوات المجانية

من خلال التجربة العملية، أوصي كبداية بأدوات مجانية أو مفتوحة المصدر تساعدك على العمل مع AI Agents بدون تكلفة عالية:

| الأداة | لماذا قد تبدأ بها؟ |
|---|---|
| [OpenCode](recommended-agents/opencode/README.md) | وكيل برمجة مفتوح المصدر يعمل من الترمينال ويدعم workflows وagents مخصصة. |
| [Gemini CLI](recommended-agents/gemini-cli/README.md) | وكيل مفتوح المصدر من Google لاستخدام Gemini داخل الترمينال مع سياق المشروع. |
| [Arena.ai](recommended-agents/generative-ai/arena-ai.md) | منصة مفيدة لتجربة ومقارنة نماذج الذكاء التوليدي. |

هذه توصيات عملية وليست إعلانا مدفوعا. راجع التوثيق الرسمي دائما لأن الخطط والميزات قد تتغير.

## مسار استخدام مقترح

| المرحلة | الملف المناسب |
|---|---|
| فهم المشروع | [analyze-project](skills/analyze-project/SKILL.md) |
| كتابة مهمة واضحة | [AI Task Card](templates/ai-task-card.md) |
| تنفيذ آمن | [Safe Coding Prompts](prompts/safe-coding-prompts.md) |
| تصحيح خطأ | [Debugging Prompts](prompts/debugging-prompts.md) |
| تحسين واجهة | [UI/UX Prompts](prompts/ui-ux-prompts.md) |
| مراجعة الناتج | [Review AI Changes](checklists/review-ai-changes.md) |
| التجهيز للنشر | [Before Deploy](checklists/before-deploy.md) |

## خريطة المجلدات

```text
tools/       روابط أدوات مفيدة
prompts/     Prompts جاهزة للنسخ
rules/       قواعد AI Agents
skills/      Workflows منظمة لمهام متكررة
checklists/  قوائم تحقق قبل وبعد العمل
templates/   قوالب جاهزة للمشاريع والمهام
examples/    أمثلة عملية Bad vs Good
recommended-agents/ توصيات عملية لأدوات مجانية ومفتوحة المصدر
```

## أمثلة مشاكل يحلها

- "الوكيل عدل ملفات كثيرة بدون داع."
- "أريد Prompt واضح لإصلاح Bug بدون Refactor."
- "أحتاج قواعد Cursor أو Codex لمشروع Next.js."
- "أريد مراجعة كود مكتوب بالذكاء الصناعي."
- "أريد تحسين واجهة عربية RTL بدون تغيير المنطق."
- "أحتاج Checklist قبل نشر المشروع."

## ماذا لا يفعل هذا المستودع؟

- لا يضمن أن مخرجات الذكاء الصناعي صحيحة دائما.
- لا يغني عن مراجعة الكود يدويا.
- لا يقدم استشارات أمنية متقدمة.
- لا يحل محل Git أو الاختبارات أو Code Review.
- لا يطلب منك مشاركة أسرار المشروع أو مفاتيح API.

## مبادئ الأمان مع AI Agents

- لا تبدأ بدون Git branch أو نسخة احتياطية.
- اطلب من الوكيل قراءة المشروع قبل التعديل.
- حدد الملفات أو المجلدات المسموح تعديلها.
- اكتب ما لا يجب تغييره بوضوح.
- شغل الاختبارات أو build بعد التعديلات.
- راجع diff بنفسك، خصوصا الملفات الحساسة مثل auth وpayments وdatabase.
- لا تشارك أسرار المشروع أو مفاتيح API داخل المحادثة.

## مواضيع GitHub مقترحة

`arabic` `ai-tools` `coding-agents` `prompts` `cursor-ai` `codex` `cline` `opencode` `github-copilot` `developer-tools` `ai-safety` `prompt-engineering`

## المساهمة

المساهمات مرحب بها. اقرأ [CONTRIBUTING.md](CONTRIBUTING.md) قبل فتح Pull Request. نفضل الإضافات العملية المختصرة، والروابط الرسمية، والأمثلة القابلة للنسخ.

## الترخيص

هذا المشروع متاح تحت رخصة [MIT](LICENSE).
