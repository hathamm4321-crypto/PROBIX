# PROBIX

**لغة برمجية للمخططين الحضريين · A programming language for urban planners**

الفكرة والتطوير: **هيثم عالي السفياني** · Founder and developer: **HAITHAM AALI ALSUFYANI**

![PROBIX Studio](studio.png)

### [⬇️ تحميل لويندوز · Download for Windows](../../releases/latest)

[شرح PROBIX بالصور والفيلم · See how it works](https://haitham-alsufyani.netlify.app/?lang=ar#probix)

<div dir="rtl">

## وش تسوي؟

تكتب قرارك التخطيطي كودًا: عرض الشارع، وعدد القطع، ومكان السكن والحدائق والخدمات. وهي ترسم المخطط، وتحسب أرقامه، وتطلعه مجسمًا ثلاثي الأبعاد. تعمل على جهازك دون إنترنت.

- حساب بالوحدات: لو جمعت مترًا مع هكتار، توقفك وتبين مكان الخطأ.
- خرائط PDF بمقياس رسم، ورسومات DXF، ومجسمات GLB.
- برنامج PROBIX Studio بالعربية والإنجليزية.

## طريقة التشغيل

1. حمّل الملف المضغوط من صفحة [Releases](../../releases/latest)، وفكه في مجلد قصير مثل `C:\PROBIX`.
2. افتح مجلد `PROBIX` وشغّل `PROBIX Studio.exe`.
3. افتح المثال `example\plan_10ha.pbx` واضغط F5.

المتطلبات: ويندوز 64 بت، ومساحة فارغة نحو 1.5 جيجابايت. قد يعرض ويندوز تحذيرًا لأن البرنامج غير موقّع رقميًا بعد.

## مهم

- النسخة 0.1.0 **تجريبية**: من 45 مكتبة، 7 اكتملت خصائصها الأولى، و23 جزئية، و15 مخطط لها فقط.
- بيانات الأمثلة افتراضية، ولا يحتوي البرنامج على اشتراطات سعودية رسمية.
- راجع النتائج قبل الاعتماد عليها في أي قرار.

</div>

![مخطط من PROBIX](plan.png)

*تصميم افتراضي من PROBIX، والرندر في Blender · A hypothetical design made in PROBIX, rendered in Blender*

## In English

Write planning decisions as code, such as street width, plots, homes, parks and services. PROBIX draws the plan, calculates its figures with real units, and builds a 3D model. It runs offline.

```probix
let avenue       = 20 m
let local_street = 10 m
let lots_in_row  = 6
```

1. Download the ZIP from [Releases](../../releases/latest) and extract it to a short folder such as `C:\PROBIX`.
2. Run `PROBIX\PROBIX Studio.exe`.
3. Open `example\plan_10ha.pbx` and press F5.

Needs 64-bit Windows and about 1.5 GB of free space. Windows may show a warning because the program is not digitally signed yet.

Version 0.1.0 is **experimental**. Of 45 library modules, 7 have their first feature set complete, 23 are partial and 15 are only planned. Example data are synthetic. Check results before using them for decisions.

## Credits and licence

The concept, specification and direction are the author's. The code was written with the help of Claude, an AI coding assistant made by Anthropic. PROBIX itself contains no AI component.

© 2026 HAITHAM AALI ALSUFYANI. All rights reserved. PROBIX uses open-source libraries under their own licences: see [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).