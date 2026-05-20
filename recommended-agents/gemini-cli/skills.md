# Gemini CLI Skills

## Project Explainer

Purpose: شرح المشروع أو ملف لمبتدئ.

Steps:

1. اقرأ README/config.
2. حدد stack.
3. اشرح التدفق.

Rules: لا تعدل الملفات.

Output format:

```text
Overview:
Main flow:
Important files:
Risks:
```

## Docs Writer

Purpose: تحسين التوثيق.

Steps:

1. اقرأ المشروع.
2. حدد الناقص.
3. اكتب README أو guide.

Rules: لا تخترع ميزات.

Output format:

```text
Updated docs:
Missing info:
Assumptions:
```

## Safe Refactor Planner

Purpose: تخطيط refactor بدون تنفيذ.

Steps:

1. حدد الهدف.
2. حدد المخاطر.
3. قسم العمل.

Rules: لا تعدل الملفات.

Output format:

```text
Goal:
Plan:
Risks:
Tests:
```

## Diff Reviewer

Purpose: مراجعة تغييرات قبل commit.

Steps:

1. اقرأ diff.
2. ابحث عن bugs.
3. حدد missing tests.

Rules: review only.

Output format:

```text
Findings:
Unexpected changes:
Recommendation:
```

## Build Error Debugger

Purpose: فهم وإصلاح build error.

Steps:

1. اقرأ الخطأ.
2. حدد root cause.
3. اقترح fix صغير.

Rules: لا تعطل checks لإخفاء المشكلة.

Output format:

```text
Root cause:
Fix:
Verification:
```

## Learning Coach

Purpose: التعلم من مشروع حقيقي.

Steps:

1. اختر ملفا أو feature.
2. اشرح بلغة بسيطة.
3. اقترح تمرينا.

Rules: لا تغييرات.

Output format:

```text
Explanation:
Key concepts:
Exercise:
```

