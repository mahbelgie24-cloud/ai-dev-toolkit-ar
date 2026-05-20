# Gemini CLI

## ما هو Gemini CLI؟

Gemini CLI هو أداة لاستخدام Gemini من الترمينال مع سياق المشروع. يمكن أن يساعد في فهم الملفات، كتابة توثيق، مراجعة diff، التخطيط، وبعض مهام البرمجة حسب الإعدادات والتوفر الرسمي.

## لماذا أوصي به؟

Gemini CLI من أفضل الخيارات المجانية/المفتوحة المصدر التي أوصي بها كبداية لمن يريد استخدام Gemini داخل الترمينال مع سياق المشروع.

## تحذير أمان مهم

ثبّت Gemini CLI من المصادر الرسمية فقط، مثل مستودع Google الرسمي أو التوثيق الرسمي. تجنب روابط early access غير معروفة، حزم npm مجهولة، أو أوامر terminal من مصادر غير موثوقة.

## متى تستخدمه؟

- شرح مشروع أو ملف لمبتدئ.
- تحسين README أو docs.
- إنشاء خطة تنفيذ.
- مراجعة diff قبل commit.
- فهم errors وbuild failures.

## متى لا تستخدمه؟

- عندما يتطلب الأمر تعديلات حساسة في auth أو payments بدون مراجعة.
- إذا لم تكن متأكدا من مصدر التثبيت.
- إذا كان prompt يحتوي secrets أو مفاتيح API.
- كبديل عن tests أو code review.

## أفضل Workflow

1. افتح branch جديد.
2. اطلب تحليل المشروع بدون تعديل.
3. اطلب خطة قبل التنفيذ.
4. نفذ مهمة صغيرة.
5. راجع `git diff`.
6. شغل checks المتاحة.
7. اطلب final report.

## ملفات هذا القسم

- [setup-guide.md](setup-guide.md)
- [best-practices.md](best-practices.md)
- [performance-prompts.md](performance-prompts.md)
- [rules.md](rules.md)
- [skills.md](skills.md)
- [examples.md](examples.md)

