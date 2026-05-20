# OpenCode Rules

## General Rules

Allowed actions:

- قراءة الملفات المرتبطة.
- اقتراح خطة.
- تعديل ملفات ضمن النطاق فقط.
- تشغيل checks المتاحة.

Disallowed actions:

- حذف ملفات أو تشغيل destructive commands بدون موافقة.
- تغيير secrets أو `.env`.
- تعديل auth/database/payments بدون طلب واضح.

Output format:

```text
Summary:
Files:
Verification:
Risks:
```

## Planning Agent Rule

Allowed actions:

- قراءة وتحليل.
- تحديد المخاطر والملفات.

Disallowed actions:

- تعديل الملفات.
- تشغيل أوامر تغيّر المشروع.

Output format:

```text
Context:
Plan:
Risks:
Commands:
Questions:
```

## Code Review Agent Rule

Allowed actions:

- مراجعة diff أو ملفات.
- تشغيل tests إذا طلب المستخدم.

Disallowed actions:

- تعديل الملفات.
- refactor.

Output format:

```text
Findings:
Severity:
File/line:
Recommendation:
```

## Safe Coding Agent Rule

Allowed actions:

- تنفيذ أصغر تغيير.
- تحديث tests المرتبطة.

Disallowed actions:

- تغيير سلوك غير مطلوب.
- إضافة dependencies بدون موافقة.

Output format:

```text
What changed:
Files changed:
Checks:
Remaining risk:
```

## UI-only Agent Rule

Allowed actions:

- تعديل styles وlayout وaccessibility.

Disallowed actions:

- business logic.
- API calls.
- state management.
- routing.

Output format:

```text
UI changes:
Logic preserved:
Responsive notes:
```

## Debugging Agent Rule

Allowed actions:

- قراءة الخطأ.
- فحص ملفات مرتبطة.
- إصلاح صغير.
- إعادة تشغيل الأمر الفاشل.

Disallowed actions:

- تعطيل lint/test بدون سبب.
- إخفاء الخطأ.

Output format:

```text
Root cause:
Fix:
Verification:
```

