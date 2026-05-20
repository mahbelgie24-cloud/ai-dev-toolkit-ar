# مثال مهمة AI آمنة

## Context

مشروع Next.js يحتوي صفحة تسجيل دخول. المستخدمون لا يستطيعون رؤية رسالة الخطأ عند فشل تسجيل الدخول.

## Goal

إظهار رسالة خطأ واضحة عند فشل login.

## Scope

Allowed:

- `app/login/page.tsx`
- ملفات components المرتبطة بالـ login فقط

Do not change:

- database schema
- auth provider
- routing
- API response shape

## Prompt

```text
اقرأ ملفات login المرتبطة فقط.
المطلوب: إظهار رسالة خطأ واضحة عند فشل تسجيل الدخول.
نفذ أصغر تغيير ممكن.
لا تغير auth flow أو API أو routing أو database schema.
بعد التعديل شغل lint أو typecheck إن وجدا.
اكتب تقريرا بالملفات المعدلة وطريقة التحقق.
```

