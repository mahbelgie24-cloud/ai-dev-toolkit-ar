# Bad vs Good Prompts

## متى أستخدم هذا الملف؟

عندما تريد تحويل طلب عام إلى Prompt قابل للتنفيذ بأمان.

| الطلب الضعيف | لماذا ضعيف؟ | Prompt أفضل |
|---|---|---|
| Fix my code | لا يوجد خطأ أو نطاق | `اقرأ الخطأ التالي وحدد السبب، ثم أصلح بأصغر تغيير ممكن داخل الملفات المرتبطة فقط: [error]` |
| Make design better | غير محدد | `حسن UI للصفحة [x] فقط. لا تغير logic أو API أو routing. ركز على spacing وtypography وresponsive.` |
| Add login | ميزة كبيرة وغامضة | `أنشئ خطة لإضافة login أولا. حدد الملفات، auth approach، المخاطر، ومعايير القبول. لا تعدل الآن.` |
| Build full app | نطاق ضخم | `حوّل الفكرة إلى MVP من 3 ميزات فقط، ثم أنشئ خطة تنفيذ على مراحل.` |
| Make it professional | ذوقي وغير قابل للقياس | `حسن README ليحتوي setup, usage, commands, structure, limitations بلغة واضحة.` |
| There is an error | لا توجد بيانات | `هذا هو الأمر والخطأ الكامل. اشرح root cause قبل التعديل: [command] [error]` |
| Deploy it | خطير وغامض | `راجع جاهزية النشر فقط: env, build, auth URLs, database migrations, security. لا تنشر فعليا.` |

