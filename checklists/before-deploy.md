# Checklist قبل النشر

## متى أستخدمها؟

قبل نشر المشروع إلى production أو مشاركة demo مهم.

## كيف أستخدمها؟

نفذ البنود حسب نوع مشروعك، وتجاوز ما لا ينطبق مع سبب واضح.

- [ ] Environment variables موجودة في بيئة النشر.
- [ ] لا توجد secrets داخل repo.
- [ ] build ينجح.
- [ ] lint ينجح أو المشاكل معروفة.
- [ ] typecheck ينجح إن وجد TypeScript.
- [ ] tests المهمة تعمل.
- [ ] database migrations مراجعة ومطبقة بالترتيب الصحيح.
- [ ] Auth callback URLs وredirects صحيحة.
- [ ] CORS وcookies مضبوطان.
- [ ] صفحات error/loading موجودة عند الحاجة.
- [ ] الأداء مقبول للصفحات الرئيسية.
- [ ] monitoring أو error reporting جاهز إن كان المشروع production.

