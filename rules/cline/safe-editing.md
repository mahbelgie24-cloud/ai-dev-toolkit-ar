# Cline Safe Editing

## الهدف

تقليل التغييرات غير المقصودة أثناء تنفيذ Cline لمهام برمجية.

## القواعد

- عدل الملفات الضرورية فقط.
- لا تستخدم refactor كجزء من bug fix إلا إذا طلب.
- لا تضف dependency بدون موافقة.
- لا تغير database migrations أو auth أو payment logic بدون طلب واضح.
- بعد كل تعديل مهم، راجع diff واشرح السبب.

