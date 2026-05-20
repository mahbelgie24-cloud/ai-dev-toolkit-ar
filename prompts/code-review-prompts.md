# Prompts مراجعة الكود

## Senior Engineer Review

```text
راجع هذا الكود كمطور senior.
ركز على bugs، edge cases، maintainability، ووضوح الكود.
لا تعدل الملفات.
أخرج findings مرتبة حسب الخطورة مع file/line إن أمكن.
```

## Security Review

```text
راجع الكود أمنيا.
ركز على auth، secrets، validation، injection، permissions، وdata exposure.
لا تقترح تغييرات عامة؛ اربط كل ملاحظة بسطر أو سلوك واضح.
```

## Performance Review

```text
راجع الأداء.
ابحث عن loops مكلفة، requests متكررة، rendering زائد، queries غير فعالة، وbundle bloat.
اقترح تحسينات عملية فقط.
```

## Accessibility Review

```text
راجع accessibility للواجهة.
ركز على keyboard، screen readers، contrast، labels، وsemantic HTML.
رتب المشاكل حسب تأثيرها على المستخدم.
```

## Maintainability Review

```text
راجع قابلية الصيانة.
ابحث عن duplication، أسماء غير واضحة، مسؤوليات مختلطة، وcomplexity غير ضرورية.
لا تطلب refactor كبير إلا عند وجود سبب قوي.
```

## AI-generated Code Review

```text
راجع هذا الكود باعتباره قد يكون مولدا بواسطة AI.
ابحث عن:
- حلول تبدو صحيحة لكنها لا تطابق متطلبات المشروع
- كود غير مستخدم
- حالات فشل مخفية
- تغييرات غير ضرورية
- missing tests
```

## Pull Request Review

```text
راجع هذا Pull Request.
اكتب:
- ملخص التغيير
- أهم المخاطر
- bugs محتملة
- tests ناقصة
- قرار مقترح: approve / request changes / comment
```

