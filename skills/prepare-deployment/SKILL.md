# Skill: Prepare Deployment

## متى أستخدمها؟

قبل نشر مشروع على Vercel أو Netlify أو Render أو أي بيئة production.

## كيف أستخدمها؟

اطلب مراجعة جاهزية النشر بدون تعديل production settings إلا بموافقة.

## Checklist

- افحص env variables المطلوبة.
- راجع build command.
- شغل lint/typecheck/build إن كانت متاحة.
- راجع database migrations.
- راجع auth callback URLs وcookies.
- تأكد من عدم تسريب secrets.
- راجع performance basics.
- حدد monitoring أو error reporting إن وجد.

## Final Report

```text
Ready/Not ready:
Required env vars:
Build result:
Security concerns:
Deployment steps:
Known limitations:
```

