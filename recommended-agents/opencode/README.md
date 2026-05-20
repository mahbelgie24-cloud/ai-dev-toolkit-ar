# OpenCode

## ما هو OpenCode؟

OpenCode هو AI coding agent يمكن استخدامه من الترمينال، ومعه إمكانات لتخصيص workflows وagents حسب طريقة عملك. راجع التوثيق الرسمي دائما لأن الميزات وطريقة التثبيت قد تتغير.

## لماذا أوصي به؟

OpenCode من أفضل الخيارات المجانية/المفتوحة المصدر التي أوصي بها كبداية عملية لمن يريد AI coding agent قابل للتخصيص.

## متى تستخدمه؟

- تحليل مشروع قبل التعديل.
- تنفيذ مهام برمجية صغيرة ومحددة.
- مراجعة diff قبل commit.
- إنشاء agents مخصصة مثل planning أو review أو safe coding.
- تشغيل workflows متكررة داخل repo.

## متى لا تستخدمه؟

- عندما لا تفهم الأوامر التي سيشغلها.
- عند وجود secrets داخل الملفات أو prompt.
- لإجراء refactor واسع بدون tests.
- لتعديل auth أو payments أو database بدون خطة ومراجعة.

## أفضل Workflow

1. افتح branch جديد.
2. اطلب تحليل المشروع بدون تعديل.
3. استخدم planning قبل أي تعديل.
4. نفّذ مهمة صغيرة واحدة.
5. راجع diff.
6. شغّل lint/typecheck/build إن وجدت.
7. اطلب final report.

## ملفات هذا القسم

- [setup-guide.md](setup-guide.md)
- [best-practices.md](best-practices.md)
- [performance-prompts.md](performance-prompts.md)
- [rules.md](rules.md)
- [skills.md](skills.md)
- [examples.md](examples.md)

