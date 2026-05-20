# Prompts UI/UX

> قاعدة ثابتة: لا تغير business logic أو API calls أو database schema أو authentication أو routing أو state management إلا إذا كان ذلك مطلوبا وموافقا عليه.

## تحسين UI فقط

```text
حسن واجهة الصفحة التالية فقط:
[اسم الصفحة أو الملفات]

المسموح:
- HTML/JSX structure
- CSS/Tailwind/classes
- spacing, typography, colors, layout
- accessibility attributes عند الحاجة

الممنوع:
- business logic
- API calls
- database schema
- authentication
- routing
- state management

حافظ على نفس الوظائف الحالية.
```

## تحسين تصميم عربي RTL

```text
حسن تجربة RTL العربية في هذه الواجهة.
تأكد من:
- اتجاه النصوص والعناصر
- محاذاة مناسبة
- line-height مريح للعربية
- عدم قص النصوص
- دعم mobile

لا تغير منطق العمل أو API أو state.
```

## تحسين Responsive Layout

```text
اجعل الواجهة responsive على mobile/tablet/desktop.
لا تغير البيانات أو المنطق.
ركز على:
- grids
- spacing
- overflow
- button sizes
- readable text
```

## تحسين Landing Page

```text
حسن landing page لتكون أوضح وأكثر مهنية.
لا تضف ادعاءات غير مثبتة.
لا تغير routing أو forms logic.
حسن:
- hero section
- CTA
- sections order
- readability
- responsive behavior
```

## تحسين Dashboard UX

```text
حسن UX للوحة التحكم.
ركز على قابلية المسح السريع:
- hierarchy
- tables
- filters
- empty/loading/error states
- consistent spacing

لا تغير API calls أو state management.
```

## Accessibility Review

```text
راجع الواجهة من ناحية accessibility ثم أصلح المشاكل البسيطة فقط.
ركز على:
- labels
- keyboard navigation
- contrast
- alt text
- semantic HTML

لا تغير منطق العمل.
```

## Modernize Design بدون تغيير Logic

```text
حدث الشكل البصري للواجهة بشكل محافظ.
حافظ على كل الوظائف الحالية.
لا تغير business logic أو API calls أو database schema أو authentication أو routing أو state management إلا إذا كان مطلوبا وموافقا عليه.
اكتب تقريرا يوضح أن التغييرات UI-only.
```

