# OpenCode Skills

## Analyze Project

Purpose: فهم المشروع قبل التعديل.

Steps:

1. اقرأ README وملفات الإعداد.
2. حدد stack.
3. حدد scripts.
4. حدد المخاطر.

Rules: لا تعدل ملفات.

Output format:

```text
Stack:
Folders:
Scripts:
Risks:
Next steps:
```

## Safe Bug Fix

Purpose: إصلاح bug بأصغر تغيير.

Steps:

1. اقرأ الخطأ.
2. حدد السبب.
3. عدل الملف المرتبط فقط.
4. شغل التحقق.

Rules: لا refactor ولا تغيير سلوك غير مرتبط.

Output format:

```text
Root cause:
Fix:
Files:
Verification:
```

## Review Diff

Purpose: مراجعة التغييرات قبل commit.

Steps:

1. اقرأ diff.
2. ابحث عن تغييرات غير متوقعة.
3. راجع security/tests.

Rules: لا تعدل إلا بطلب.

Output format:

```text
Findings:
Unexpected changes:
Test gaps:
Recommendation:
```

## UI Only Improvement

Purpose: تحسين الواجهة بدون تغيير المنطق.

Steps:

1. حدد الصفحة.
2. حسن layout وaccessibility.
3. تحقق من responsive.

Rules: لا business logic أو API أو routing.

Output format:

```text
UI changes:
Logic preserved:
Responsive:
```

## Prepare Deployment

Purpose: مراجعة جاهزية النشر.

Steps:

1. افحص env requirements.
2. شغل build/checks.
3. راجع auth وdatabase.

Rules: لا تنشر فعليا بدون طلب.

Output format:

```text
Ready:
Missing:
Risks:
Steps:
```

## Documentation Writer

Purpose: تحسين docs.

Steps:

1. اقرأ المشروع.
2. لا تخترع ميزات.
3. اكتب README أو guide واضح.

Rules: وثق الموجود فقط.

Output format:

```text
Docs created:
Assumptions:
Missing info:
```

