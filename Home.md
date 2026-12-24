# CHD Tool Wiki

CHD Tool is a free Windows app that converts disc images to CHD, verifies CHD files, and extracts them back, without typing any `chdman` commands. Version 3.0 also converts Xbox and Xbox 360 games, makes existing CHD files smaller, and keeps a history of what it did.

<div dir="rtl">

CHD Tool برنامج مجاني لـ Windows يحوّل صور الأقراص إلى CHD، ويتحقق من ملفات CHD، ويستخرجها، بدون ما تكتب أي أمر `chdman`. ومن الإصدار 3.0 صار يحوّل ألعاب Xbox و Xbox 360، ويصغّر ملفات CHD الموجودة عندك، ويحفظ لك سجل بالعمليات اللي سواها.

</div>

| English | العربية |
| --- | --- |
| **[Start here → Installation](EN-Installation)** | **[ابدأ من هنا ← التثبيت](AR-Installation)** |
| [Quick Start](EN-Quick-Start) | [البدء السريع](AR-Quick-Start) |
| [Settings and tools](EN-Settings) | [الإعدادات والأدوات](AR-Settings) |
| [Xbox and Xbox 360](EN-Xbox) | [Xbox و Xbox 360](AR-Xbox) |
| [Recompress CHD files](EN-Recompress) | [إعادة ضغط ملفات CHD](AR-Recompress) |
| [Explorer menu, watch folder and command line](EN-Automation) | [قائمة المستكشف ومراقبة المجلد وسطر الأوامر](AR-Automation) |
| [Troubleshooting](EN-Troubleshooting) | [حل المشكلات](AR-Troubleshooting) |

## New in 3.0 · الجديد في 3.0

- **History window**: every finished conversion, check, extraction and recompression, with
  its result and reason. It stays on your computer, and you can turn it off, limit it or
  clear it. · **سجل العمليات**: كل عملية خلصت ونتيجتها وسببها. يبقى على جهازك، وتقدر توقفه
  أو تحدّده أو تمسحه.
- **The original is deleted only when its data was read back from the new CHD.** If the
  copy cannot be compared, the original is kept and the row says why. Off by default. ·
  **الملف الأصلي ما ينحذف إلا إذا انقرأت بياناته من ملف CHD الجديد.** ولو تعذّرت المقارنة
  يبقى الأصل والسطر يقول السبب. مطفي افتراضيًا.
- **Explanations when you ask for them**: a small circled **!** beside an option opens a
  short explanation; Esc or a click outside closes it. · **الشرح لما تطلبه**: علامة **!**
  داخل دائرة جنب الخيار، تضغطها يطلع شرح قصير، وEsc أو ضغطة برّا تسكّره.
- **After an unexpected close**, the next start offers to add the files that did not
  finish. Nothing starts on its own. · **بعد إغلاق مفاجئ**، أول تشغيل يعرض عليك تضيف
  الملفات اللي ما خلصت. ولا شي يبدأ لحاله.
- **Long paths** (over 260 characters) work, and **Esc** closes a tool window when nothing
  is running in it. · **المسارات الطويلة** تشتغل، و**Esc** يقفل نافذة الأداة لما ما يكون
  فيها شي شغال.

## For developers · للمطورين

Nothing here is needed to use the app.

- Source, tests and gates: [`release/v3.0.0`](https://github.com/HAKAMIQ/HakamiqChdTool.App/tree/release/v3.0.0).
- Each release ships a CycloneDX SBOM (`sbom.cdx.json`) and the Corresponding Source of
  the bundled `igir`, next to the ZIPs.
- The UI is WPF on .NET 10, bilingual with full RTL mirroring. Shared controls come from
  `HkDesignSystem.WPF`, used as scoped controls only — the app owns its own theme and
  language, and never calls `HkTheme.Initialize`.
- Build and qualification scripts live in `scripts/`: `VerifyRepo.ps1` (repository
  conventions), `RelOutGate.ps1` (release output gate), `PackRel.ps1` (packaging),
  `GenerateSbom.ps1`.


> CHD Tool does not include games, ROMs, BIOS files, disc images, or Redump databases. Use it only with files you own or are allowed to process.
