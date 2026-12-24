# HAKAMIQ CHD Tool — Wiki

**Free Windows Disc Image Management Tool**

Convert, verify, extract, and recompress disc images without manual `chdman` commands. Supports Xbox and Xbox 360 conversion, operation history, and verified source deletion.

<div dir="rtl">

برنامج مجاني لنظام Windows لتحويل صور الأقراص والتحقق منها واستخراجها وإعادة ضغطها، دون الحاجة إلى كتابة أوامر `chdman`، مع دعم Xbox وXbox 360 وسجل العمليات وحماية الملفات الأصلية.

</div>

---

## Documentation | دليل الاستخدام

| English | العربية |
| :--- | ---: |
| **[Installation](EN-Installation)** | **[التثبيت](AR-Installation)** |
| [Quick Start](EN-Quick-Start) | [البدء السريع](AR-Quick-Start) |
| [Settings & Tools](EN-Settings) | [الإعدادات والأدوات](AR-Settings) |
| [Xbox & Xbox 360](EN-Xbox) | [Xbox وXbox 360](AR-Xbox) |
| [CHD Recompression](EN-Recompress) | [إعادة ضغط CHD](AR-Recompress) |
| [Automation & CLI](EN-Automation) | [الأتمتة وسطر الأوامر](AR-Automation) |
| [Troubleshooting](EN-Troubleshooting) | [حل المشكلات](AR-Troubleshooting) |

---

## What's New in 3.0 | الجديد في الإصدار

| Feature | الميزة |
| :--- | ---: |
| Xbox & Xbox 360 conversion | تحويل ألعاب Xbox وXbox 360 |
| CHD recompression | إعادة ضغط ملفات CHD |
| Local operation history | سجل العمليات المحلي |
| Verified source deletion | حذف الأصل بعد التحقق |
| Interrupted operation recovery | استعادة العمليات غير المكتملة |
| Contextual help | شرح الخيارات عند الطلب |
| Long path support (260+) | دعم المسارات الطويلة |
| Esc to close idle tool windows | إغلاق نوافذ الأدوات الخاملة بزر Esc |

## Data Protection | حماية البيانات

- Source deletion requires successful data read-back verification.
- Original files are preserved if verification cannot be completed.
- Automatic source deletion is disabled by default.
- Operation history is stored locally and can be disabled, limited, or cleared.
- Interrupted operations never restart automatically.

<div dir="rtl">

- لا يُحذف الملف الأصلي إلا بعد التحقق من بياناته.
- يُحتفظ بالأصل عند تعذّر التحقق.
- الحذف التلقائي معطّل افتراضيًا.
- يُحفظ سجل العمليات محليًا ويمكن تعطيله أو تحديد حجمه أو مسحه.
- لا تُستأنف العمليات المتوقفة تلقائيًا.

</div>

---

## Technical Overview | المعلومات التقنية

| Component | Technology |
| :--- | :--- |
| Platform | Windows Desktop |
| Language | C# |
| Framework | .NET 10 |
| UI Framework | WPF |
| Design System | HkDesignSystem.WPF |
| Localization | English / Arabic — Full RTL |
| CHD Backend | chdman |
| SBOM | CycloneDX |

The application owns its theme and localization. `HkDesignSystem.WPF` is used as scoped controls without calling `HkTheme.Initialize`.

### Developer Resources

- [Source Code — release/v3.0.0](https://github.com/HAKAMIQ/HakamiqChdTool.App/tree/release/v3.0.0)
- `scripts/VerifyRepo.ps1` — Repository validation
- `scripts/RelOutGate.ps1` — Release validation
- `scripts/PackRel.ps1` — Release packaging
- `scripts/GenerateSbom.ps1` — SBOM generation

Each release includes `sbom.cdx.json` and the Corresponding Source of the bundled `igir`.

---

## Legal Notice | تنبيه قانوني

> CHD Tool does not include games, ROMs, BIOS files, disc images, or Redump databases. Use it only with files you own or are authorized to process.

<div dir="rtl">

لا يتضمن البرنامج ألعابًا أو ملفات ROM أو BIOS أو صور أقراص أو قواعد بيانات Redump. استخدمه فقط مع الملفات التي تمتلكها أو لديك تصريح بمعالجتها.

</div>

---

**Developed by [HAKAMIQ](https://github.com/HAKAMIQ)**
