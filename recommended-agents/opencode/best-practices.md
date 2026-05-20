# OpenCode Best Practices

## متى أستخدمها؟

قبل وأثناء العمل اليومي مع OpenCode.

## ممارسات عملية

- استخدم مهام صغيرة وواضحة.
- استخدم planning agent قبل coding.
- راجع الأوامر قبل الموافقة.
- حافظ على branch نظيف.
- استخدم `git diff` بعد كل مهمة.
- شغّل checks المتاحة: lint, typecheck, build, test.
- تجنب refactors الواسعة.
- احم ملفات auth وdatabase وpayments و`.env`.
- اطلب final report بعد كل مهمة.

## Prompt مختصر كبداية

```text
Analyze the repository first. Do not edit files.
Return the relevant files, risks, available scripts, and a safe plan.
```

