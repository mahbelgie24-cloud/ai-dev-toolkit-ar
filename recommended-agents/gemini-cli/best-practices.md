# Gemini CLI Best Practices

## أفضل استخدامات

- شرح المشاريع والملفات.
- كتابة وتحسين التوثيق.
- التخطيط قبل البرمجة.
- مراجعة diff.
- تصحيح build errors.
- التعلم وشرح المفاهيم.

## ممارسات مهمة

- اطلب analysis قبل editing.
- استخدم مهام صغيرة ومركزة.
- اطلب منه فحص الملفات والأوامر أولا.
- قل له: لا تخترع أوامر، افحص package files أولا.
- استخدم `git diff` بعد أي تعديل.
- لا تعرض secrets أو env values.
- اطلب final report.

## Prompt بداية آمن

```text
Inspect this repository and explain it.
Do not edit files.
Do not invent commands.
Read package/config files first and return available scripts.
```

