<div dir="rtl" align="center">

# تعريب 1000xRESIST — العربية

تعريب عربي لِـ 1000xRESIST (نسخة Steam): نصوص اللعبة بالعربية، مع خط عربي واتجاه صحيح.

![الإصدار](https://img.shields.io/github/v/release/yumorgan34-netizen/1000xRESIST-Arabic?style=flat-square&label=version&color=2ea44f)
![المنصة](https://img.shields.io/badge/platform-Windows-0b6fc2?style=flat-square)
![السعر](https://img.shields.io/badge/price-free-2ea44f?style=flat-square)

[**⬇️ تحميل التعريب v1.2**](https://github.com/yumorgan34-netizen/1000xRESIST-Arabic/releases/latest) · [سجل الإصدارات](https://github.com/yumorgan34-netizen/1000xRESIST-Arabic/releases) · [الإبلاغ عن مشكلة](https://github.com/yumorgan34-netizen/1000xRESIST-Arabic/issues/new) · [ملاحظات الحقوق](NOTICE.md)

</div>

<div dir="rtl">

## عن التعريب

مغامرة خيال علمي: بعد ألف عام، تعيش «Watcher» في عالم تحت الأرض وتخدم «ALLMOTHER»، إلى أن تكتشف سرًا يغيّر كل شيء. التعريب يغطّي **24,158 نصًا** (منها 21,513 نصًا قابلًا للترجمة): الحوار والقصة والقوائم والإعدادات والرسائل، بخط عربي واتجاه صحيح.

| | |
|---|---|
| **اللعبة** | 1000xRESIST |
| **المعرّف على Steam** | [1675830](https://store.steampowered.com/app/1675830) |
| **المنصة** | Steam · Windows |
| **الإصدار** | v1.2 — 2026-12-25 |
| **حجم الحزمة** | 135.9 م.ب |
| **صيغة التوزيع** | حزمة ZIP — برنامج تثبيت + ملفات ترجمة |

## ما الذي يشمله

- القوائم والإعدادات والرسائل.
- الحوار والقصة والنصوص التي تظهر أثناء اللعب.
- خط عربي واتجاه صحيح للنصوص.

## قبل التثبيت

- نسخة أصلية من **1000xRESIST** على Steam (رقم اللعبة 1675830) — Windows.
- إغلاق اللعبة تمامًا قبل التثبيت.

## التثبيت

1. أغلق اللعبة تمامًا من Steam.
2. فك ضغط الحزمة في مجلد فارغ.
3. انقر نقرًا مزدوجًا على `1000xRESISTArabic.exe`.
4. تأكّد من مجلد اللعبة (المجلد الذي فيه `1000xRESIST.exe`). يكتشف البرنامج المجلد تلقائيًا من Steam عادةً؛ إن لم يظهر فاضغط **استعراض**.
5. اضغط **ثبّت التعريب**.
6. افتح اللعبة.

بديل بسطر الأوامر من داخل مجلد الحزمة:

```bat
1000xRESISTArabic.exe --install --game "مسار مجلد اللعبة"
```

البرنامج لا يحتاج Python ولا اتصالًا بالإنترنت. يتحقق من ملفات اللعبة، ويأخذ نسخة احتياطية من كل ملف أصلي، ثم يثبّت التعريب. لا تُلمس ملفات الحفظ.

## الإزالة والاستعادة

1. أغلق اللعبة.
2. شغّل `1000xRESISTArabic.exe` نفسه واضغط **أزل التعريب**، أو نفّذ من موجه الأوامر داخل مجلد الحزمة:

```bat
1000xRESISTArabic.exe --uninstall --game "مسار مجلد اللعبة"
```

3. بديل دائم: Steam ← خصائص اللعبة ← الملفات المثبّتة ← **التحقق من سلامة ملفات اللعبة**.

> النسخ الاحتياطية داخل مجلد اللعبة تُستخدم للاستعادة عند الإزالة. ملفات الحفظ خارج نطاق التعريب تمامًا.

## التحقق من الحزمة

```bat
certutil -hashfile 1000xRESIST_Arabic_v1.2.zip SHA256
```

البصمة الصحيحة موجودة في `SHA256SUMS.txt`.

## تحذير برامج الحماية

البرنامج لا يتصل بالإنترنت، ولا يحتاج صلاحيات مدير، ولا يكتب في سجل النظام. بعض برامج الحماية تنبّه على البرامج غير الموقّعة. لا تعطّل الحماية: استثنِ مجلد الحزمة أو افحص الملف في VirusTotal أو قارن البصمة في `SHA256SUMS.txt`.

## حدود التعريب

- التعريب يستبدل النصوص الأصلية بالعربية داخل ملفات اللعبة.
- الصور والنصوص المطبوعة فيها تبقى كما هي.
- بعض النصوص الطويلة قد تُقص في الصناديق الضيقة.
- إن ظهرت مربعات مكان الحروف، أرسل صورة الشاشة.
- الترجمة غير رسمية، أُعدّت لهذه اللعبة وحدها؛ وأي تحديث من المطوّر قد يحتاج نسخة جديدة.
- صفحة التعريب لا تقدّم دعمًا لأي نسخة مقرصنة.

## سجل التغييرات

### v1.2 — 2026-12-25

- حزمة جديدة ببرنامج تثبيت محدّث (إصلاحات في البرنامج).
- التعريب نفسه بلا تغيير في النصوص.

### v1.1 — 2026-12-25

- حزمة جديدة (135.9 م.ب) ببرنامج تثبيت بنقرة مزدوجة: يكتشف مجلد اللعبة، وفيه **ثبّت التعريب** و**أزل التعريب**، ولا يحتاج Python ولا اتصالًا بالإنترنت.
- التعريب نفسه (24,158 نصًا) بلا تغيير في النصوص.

### v1.0 — 2026-12-23

- الإصدار الأول: نصوص اللعبة بالعربية (24,158 نصًا) بخط عربي واتجاه صحيح.

## الاعتمادات والحقوق

- **اللعبة:** 1000xRESIST — تطوير sunset visitor 斜陽過客 · نشر Fellow Traveller.
- **القناة:** The Missing Level — ألعبني بالعربي · [يوتيوب](https://www.youtube.com/@TheMissingLevel) · [ريديت](https://www.reddit.com/user/playonarabic/)
- **التوزيع:** مجاني، ويُمنع بيعه أو الانتفاع منه ماديًا.
- **البلاغات:** Issues في المستودع

> [!NOTE]
> أسماء اللعبة وشعارها وأصولها ملك لأصحابها وناشريها. هذا المستودع يوزّع ملفات ترجمة من إنتاجنا فقط،
> ولا يحتوي أي أصل من أصول اللعبة. التفاصيل في [NOTICE.md](NOTICE.md).

</div>

---

## English

An Arabic localization for 1000xRESIST (Steam): dialogue, story, menus, settings, messages and gameplay text in Arabic, with an Arabic font and correct direction.

Install: close the game, unzip the pack, run `1000xRESISTArabic.exe`, check the game folder (found automatically) and press **ثبّت التعريب** (install). No Python needed. Remove with the same tool; verifying game files in Steam also works. Save files are never touched.

Download the latest version from [Releases](https://github.com/yumorgan34-netizen/1000xRESIST-Arabic/releases).
This pack contains translation files only — no game assets. The game and its assets belong to their owners.
