<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# ربط الذاكرة

**ربط صفحات الذاكرة من نظام التشغيل**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

**العربية** · [English](docs/en/README.md)

</div>

<div dir="rtl">

صفحات ذاكرة تؤخذ من نظام التشغيل مباشرة.

## الميزات

- ربط ذاكرة بلا ملف وإلغاء ربطها
- الحماية: بلا وصول وقراءة وكتابة وتنفيذ
- تثبيت الصفحات في الذاكرة، وإعلام النظام بطريقة استعمالها
- حجم الصفحة في النظام

## التثبيت

باستعمال [سوباكس](https://github.com/sultan-language/supax)، من دليل المشروع:

<div dir="ltr">

```sh
supax add memory_map
```

</div>

## الوحدات

| الوحدة | الاسم الإنجليزي | المحتوى |
|---|---|---|
| `ربط_الذاكرة` | `memory_map` | دوال الربط |

## ملاحظات

- تعمل على لينكس وماك وفري بي إس دي. وفي غيرها لا يعرف إلا حجم الصفحة، وتعيد بقية الدوال خطأ.
- يبقى الربط حتى يلغى.

## الترخيص

[MIT](LICENSE)

</div>
