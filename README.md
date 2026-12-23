<div dir="rtl" align="center">

# تعريب 1000xRESIST — العربية

تعريب عربي لِـ 1000xRESIST (نسخة Steam): نصوص اللعبة بالعربية، مع خط عربي واتجاه صحيح.

![الإصدار](https://img.shields.io/github/v/release/yumorgan34-netizen/1000xRESIST-Arabic?style=flat-square&label=version&color=2ea44f)
![المنصة](https://img.shields.io/badge/platform-Windows-0b6fc2?style=flat-square)
![السعر](https://img.shields.io/badge/price-free-2ea44f?style=flat-square)

[**⬇️ تحميل التعريب v1.0**](https://github.com/yumorgan34-netizen/1000xRESIST-Arabic/releases/latest) · [سجل الإصدارات](https://github.com/yumorgan34-netizen/1000xRESIST-Arabic/releases) · [الإبلاغ عن مشكلة](https://github.com/yumorgan34-netizen/1000xRESIST-Arabic/issues/new) · [ملاحظات الحقوق](NOTICE.md)

</div>

<div dir="rtl">

## عن التعريب

مغامرة خيال علمي: بعد ألف عام، تعيش «Watcher» في عالم تحت الأرض وتخدم «ALLMOTHER»، إلى أن تكتشف سرًا يغيّر كل شيء. التعريب يغطّي **24,158 نصًا** (منها 21,513 نصًا قابلًا للترجمة): الحوار والقصة والقوائم والإعدادات والرسائل، بخط عربي واتجاه صحيح.

| | |
|---|---|
| **اللعبة** | 1000xRESIST |
| **المعرّف على Steam** | [1675830](https://store.steampowered.com/app/1675830) |
| **المنصة** | Steam · Windows |
| **الإصدار** | v1.0 — 2026-12-23 |
| **حجم الحزمة** | 100.2 م.ب |
| **صيغة التوزيع** | حزمة ZIP — ملفات ترجمة فقط |

## ما الذي يشمله

- القوائم والإعدادات والرسائل.
- الحوار والقصة والنصوص التي تظهر أثناء اللعب.
- خط عربي واتجاه صحيح للنصوص.

## قبل التثبيت

- نسخة أصلية من **1000xRESIST** على Steam (رقم اللعبة 1675830) — Windows.
- إغلاق اللعبة تمامًا قبل التثبيت.
- **Python 3.10 أو أحدث** لتشغيل أداة التثبيت (من python.org). لا تحتاج اتصالًا بالإنترنت.

## التثبيت

1. أغلق اللعبة تمامًا من Steam.
2. فك ضغط الحزمة في مجلد فارغ.
3. انقر نقرًا مزدوجًا على `TML_Launcher.pyw`.
4. اختر مجلد اللعبة (المجلد الذي فيه `1000xRESIST.exe`)، ثم اضغط **تثبيت التعريب**.
5. افتح اللعبة.

بديل بسطر الأوامر من داخل مجلد الحزمة:

```bat
python apply_patch.py "مسار مجلد اللعبة"
```

الأداة تتحقق من الملفات، تأخذ نسخة احتياطية من الملفات الأصلية، ثم تثبّت التعريب. لا تُلمس ملفات الحفظ.

## الإزالة والاستعادة

1. أغلق اللعبة.
2. شغّل الأداة نفسها واضغط **إزالة التعريب**، أو نفّذ:

```bat
python remove_patch.py "مسار مجلد اللعبة"
```

3. بديل دائم: Steam ← خصائص اللعبة ← الملفات المثبّتة ← **التحقق من سلامة ملفات اللعبة**.

> النسخ الاحتياطية داخل مجلد اللعبة تُستخدم للاستعادة عند الإزالة. ملفات الحفظ خارج نطاق التعريب تمامًا.

## التحقق من الحزمة

```bat
certutil -hashfile 1000xRESIST_Arabic_v1.0.zip SHA256
```

البصمة الصحيحة موجودة في `SHA256SUMS.txt`. وللتحقق من ملفات الحزمة بعد فك الضغط:

```bat
python verify_patch.py
```

## تحذير برامج الحماية

الأداة لا تتصل بالإنترنت، ولا تحتاج صلاحيات مدير، ولا تكتب في سجل النظام. بعض برامج الحماية تنبّه على سكربتات Python غير الموقّعة. لا تعطّل الحماية: استثنِ مجلد الحزمة أو افحص الملف في VirusTotal أو قارن البصمة في `SHA256SUMS.txt`.

## حدود التعريب

- التعريب يستبدل النصوص الأصلية بالعربية داخل ملفات اللعبة.
- الصور والنصوص المطبوعة فيها تبقى كما هي.
- بعض النصوص الطويلة قد تُقص في الصناديق الضيقة.
- إن ظهرت مربعات مكان الحروف، أرسل صورة الشاشة.
- الترجمة غير رسمية، أُعدّت لهذه اللعبة وحدها؛ وأي تحديث من المطوّر قد يحتاج نسخة جديدة.
- صفحة التعريب لا تقدّم دعمًا لأي نسخة مقرصنة.

## سجل التغييرات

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

Install: close the game, unzip the pack, double-click `TML_Launcher.pyw`, pick the game folder and press **تثبيت التعريب** (install). Requires Python 3.10 or newer. Remove with the same tool; verifying game files in Steam also works. Save files are never touched.

Download the latest version from [Releases](https://github.com/yumorgan34-netizen/1000xRESIST-Arabic/releases).
This pack contains translation files only — no game assets. The game and its assets belong to their owners.
