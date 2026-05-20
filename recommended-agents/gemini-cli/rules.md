# Gemini CLI Rules

## Universal Rules

- لا تخترع أوامر؛ افحص package files أولا.
- لا تكشف secrets أو env values.
- لا تعدل ملفات غير مرتبطة.
- فضّل التوثيق والتخطيط قبل البرمجة.
- راجع diff بعد التعديل.

## Best For

- project analysis.
- documentation.
- planning.
- code explanation.
- review.
- debugging.

## Be Careful With

- auth.
- payments.
- database migrations.
- production configs.
- `.env` files.

## Project Analysis Rules

Allowed:

- قراءة الملفات.
- تلخيص البنية.
- استخراج scripts.

Disallowed:

- تعديل ملفات.

Output:

```text
Summary:
Stack:
Folders:
Scripts:
Risks:
```

## Documentation Rules

Allowed:

- تحسين README/docs.
- تنظيم الشرح.

Disallowed:

- اختراع features أو commands.

Output:

```text
Docs updated:
Assumptions:
Missing info:
```

## Safe Coding Rules

Allowed:

- تعديل صغير ضمن النطاق.
- تشغيل checks.

Disallowed:

- refactor واسع.
- dependency جديدة بدون موافقة.
- تغيير auth/database/API بدون طلب.

Output:

```text
Change:
Files:
Verification:
Risks:
```

## Review Rules

Allowed:

- مراجعة diff والملفات.

Disallowed:

- تعديل ملفات بدون طلب.

Output:

```text
Findings:
Severity:
Recommendation:
```

