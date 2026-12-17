<div align="center" dir="rtl">

<img src="images/hero.svg" alt="بوكيمون بوكوبيا — تعريب مرتضى الشمري — Murtada-IQ" width="100%">

<br><br>

<a href="https://github.com/Murtada-IQ/Pokopia-PS5-Arabic/releases/latest"><img src="images/download.svg" alt="تحميل تحديث التعريب" width="290"></a>
&nbsp;&nbsp;
<a href="#التثبيت"><img src="images/install.svg" alt="طريقة التثبيت" width="290"></a>

**[الإصدارات](https://github.com/Murtada-IQ/Pokopia-PS5-Arabic/releases)** · **[التثبيت](#التثبيت)** · **[الملاحظات](https://github.com/Murtada-IQ/Pokopia-PS5-Arabic/issues/new)**

</div>

<br>

<div dir="rtl">

## أقدّم لكم بوكيمون بوكوبيا بالعربية

أنا **مرتضى الشمري — Murtada-IQ**، وأقدّم لكم النسخة العربية التي جهّزتها للعبة **Pokémon Pokopia على PS5**، بتحديث **PKG** يُثبَّت فوق حزمة اللعبة الأساسية المطابقة.

اعتمدت الترجمة العربية الأصلية والشعار من **[esa14529-alt](https://github.com/esa14529-alt/Pokopia-Arabic)**، ونقلت التعريب وهيّأت موارده لنسخة PS5، مع ضبط الخطوط وفهرس الملفات وإضافة كتابة أسماء البوكيمون بالعربية وتجهيز صور النسخة. حقوق الترجمة والشعار الأصليين محفوظة لصاحبهما.

<p align="center"><img src="images/features.svg" alt="نصوص وقوائم عربية، حروف متصلة، أسماء بوكيمون بالعربية، وتحديث PKG لنسخة PS5 المطابقة" width="100%"></p>

## النسخة التي اعتمدتها

بنيت هذا التحديث على **[الحزمة الأساسية من PSPKG](https://pspkg.com/ar/ps5/pokemon-pokopia-14643.html)** بالمواصفات التالية، وجرّبت تشغيله عندي على PS5:

| العنصر | النسخة |
| :--- | :--- |
| اللعبة | Pokémon Pokopia — PS5 |
| معرّف اللعبة | **PPSA94011** |
| إصدار الحزمة الأساسية | **01.000.000** |
| إصدار المنفذ الذي عملت عليه | **1.3.5** |
| بيانات اللعبة | **2.0.1 — update 655360** |
| خانة التعريب | **العربية — محل الإسبانية** |

يلزم استخدام **نفس حزمة الأساس** التي بنيت التحديث عليها؛ تطابق المعرّف وحده لا يضمن توافق حزم أُعيد بناؤها بطريقة مختلفة.

## التثبيت

1. حمّل ملف **PKG** من **[صفحة الإصدار](https://github.com/Murtada-IQ/Pokopia-PS5-Arabic/releases/latest)**، ضمن **Assets**.
2. تأكد من تثبيت حزمة الأساس المطابقة **PPSA94011 — 01.000.000**، ثم أغلق اللعبة.
3. انسخ تحديث التعريب إلى USB، وثبّته عبر **Debug Settings → Game → Package Installer**.
4. شغّل اللعبة واختر **العربية** من قائمة اللغات.

إذا ظلت قائمة اللغات تعرض الأسماء الأصلية، اختر **Español (España)**؛ هذه الخانة التي استخدمتها للعربية. الإنجليزية متاحة للعب بلغتها الأصلية.

اختر ملف **.pkg** في Assets؛ ملفا **Source code** اللذان ينشئهما GitHub يخصّان صفحة المشروع وموادها.

<details>
<summary><b>التوافق وملاحظات هذا الإصدار</b></summary>

### حزمة الأساس

- اسم ملف الأساس الذي اعتمدته: `Recompia PS5-[PPSA94011] [PSPKG.com].pkg`.
- معرّف المحتوى: `UP9000-PPSA94011_00-POKOPIASTORE0001`.
- اسم الملف قابل للتغيير؛ الأهم أن تكون الحزمة نفسها، لا نسخة أخرى أُعيد تغليفها.

### الملاحظات

قد تحتاج بعض العبارات أو كتابة الأسماء إلى مراجعة. إذا وجدت نصًا إنجليزيًا متبقيًا أو مشكلة عرض، أرسل لي صورة واضحة ومكان ظهوره عبر Issues.

إذا رُفض التثبيت، أرسل لي رمز الخطأ ومعرّف اللعبة وإصدار الأساس واسم الحزمة التي تستخدمها. وإذا توقفت اللعبة عند صورة البداية، أرفق سجل `ps5-game-boot` من مجلد `/data/pokopia/` إن كان متاحًا.

</details>

## الاعتماد

| العمل | صاحبه |
| :--- | :--- |
| الترجمة العربية الأصلية والشعار وأدواتها | **[esa14529-alt](https://github.com/esa14529-alt/Pokopia-Arabic)** |
| النقل والتجهيز والتعديلات الإضافية لنسخة PS5 | **مرتضى الشمري — [Murtada-IQ](https://github.com/Murtada-IQ)** |
| منفذ اللعبة على PS5 | **[CallMeBrado / Pokopia-PS5-Recomp](https://github.com/CallMeBrado/Pokopia-PS5-Recomp)** |
| أداة بناء التحديث | **[Abasow / Onix Hub](https://github.com/abasow/onix-hub)** |

أوزّع هنا **تحديث التعريب القابل للتثبيت** ضمن Releases، وأحتفظ بملفات الاستخراج والعمل خارج صفحة النشر.

<p align="center"><a href="https://github.com/Murtada-IQ/Pokopia-PS5-Arabic/issues/new"><img src="images/report.svg" alt="أرسل لي ملاحظتك" width="290"></a></p>

<p align="center"><img src="images/signature.svg" alt="مرتضى الشمري — Murtada-IQ — github.com/Murtada-IQ" width="100%"></p>

<div align="center">

**[تابعوا تعريباتي — github.com/Murtada-IQ](https://github.com/Murtada-IQ)**

<sub>عمل مجتمعي غير رسمي. حقوق اللعبة والشخصيات والعلامات التجارية والمواد الأصلية محفوظة لأصحابها.</sub>

</div>
</div>
