# Prompts تصحيح الأخطاء

## Debug Terminal Error

```text
حلل خطأ الطرفية التالي:
[الصق الخطأ كاملا]

المطلوب:
- اشرح السبب المحتمل بلغة بسيطة.
- حدد الملف أو الإعداد المرتبط.
- اقترح أصغر إصلاح.
- لا تعدل قبل شرح السبب.
```

## Debug Failing Build

```text
البناء يفشل بالأمر:
[الأمر]

والخطأ:
[الخطأ]

افحص السبب بدون تغييرات واسعة.
لا تغير إعدادات build إلا إذا كان ضروريا.
بعد الإصلاح شغل نفس الأمر وتحقق من النتيجة.
```

## Debug TypeScript Error

```text
حلل TypeScript error التالي:
[الصق الخطأ]

أصلح النوع بأصغر تعديل.
لا تستخدم any إلا إذا شرحت لماذا لا يوجد بديل عملي.
لا تغير منطق العمل.
```

## Debug Runtime Error

```text
يوجد runtime error:
[الصق الرسالة والخطوات]

حدد:
- أين يحدث الخطأ؟
- لماذا يحدث؟
- ما أصغر fix؟
- كيف نتحقق أنه انتهى؟
```

## Debug API Error

```text
API request يفشل:
Endpoint: [اكتب endpoint]
Status: [اكتب status]
Response: [الصق response]

راجع client/server contract.
لا تغير شكل response أو request إلا إذا كان الخطأ واضحا.
```

## Debug Authentication Issue

```text
يوجد خطأ في authentication:
[الوصف]

راجع flow المصادقة بحذر.
لا تطبع secrets.
لا تغير session/cookie/token policy إلا إذا كان مطلوبا.
اكتب المخاطر الأمنية قبل الإصلاح.
```

## Debug Database/Prisma Issue

```text
يوجد خطأ database أو Prisma:
[الصق الخطأ]

لا تنشئ migration قبل فهم السبب.
راجع schema والاستخدام في الكود.
اشرح هل المشكلة في query أو schema أو env أو migration.
```

## اشرح Root Cause قبل الإصلاح

```text
قبل أي تعديل، اشرح root cause المحتمل لهذه المشكلة.
ثم اقترح خطة إصلاح قصيرة.
انتظر موافقتي قبل تعديل الملفات.
```

