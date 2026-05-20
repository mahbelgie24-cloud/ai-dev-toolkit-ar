# AGENTS.md

## Project Overview

[اكتب وصف المشروع باختصار: ماذا يفعل؟ من المستخدم؟ ما أهم flows؟]

## Tech Stack

- Language: [مثال: TypeScript]
- Framework: [مثال: Next.js]
- Styling: [مثال: Tailwind CSS]
- Database: [مثال: PostgreSQL/Prisma]
- Testing: [مثال: Vitest/Playwright]

## Commands

افحص الملفات قبل تشغيل الأوامر، ولا تخترع أوامر غير موجودة.

```bash
[install command]
[dev command]
[lint command]
[typecheck command]
[test command]
[build command]
```

## Coding Standards

- حافظ على أسلوب المشروع الحالي.
- استخدم أسماء واضحة.
- اجعل التغيير صغيرا ومحدود النطاق.
- لا تضف abstractions بدون حاجة حقيقية.
- لا تضف dependencies جديدة بدون شرح وموافقة.

## Safety Rules

- اقرأ الملفات المرتبطة قبل التعديل.
- لا تغير database schema أو auth أو routing أو API contracts إلا إذا كان مطلوبا.
- لا تحذف ميزات موجودة.
- لا تعدل ملفات secrets أو `.env` بقيم حقيقية.
- لا تنفذ تغييرات كبيرة بدون خطة.

## Do Not Change

- [ملفات أو مجلدات ممنوع تعديلها]
- [سلوكيات يجب الحفاظ عليها]
- [واجهات API يجب عدم تغييرها]

## Testing Instructions

بعد التعديل، شغل الأوامر المناسبة المتاحة في المشروع. إذا لم يوجد أمر، اذكر ذلك في التقرير ولا تخترع أمرا.

## Final Report Format

اكتب في نهاية المهمة:

- Summary
- Files changed
- Verification commands and results
- Risks or follow-up needed

