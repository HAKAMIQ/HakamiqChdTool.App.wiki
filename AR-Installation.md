<div dir="rtl">

# التثبيت

[English](EN-Installation) · التالي: [البدء السريع](AR-Quick-Start)

**تحتاج:** Windows 10 أو 11 (64-bit). أداة `chdman` اللي داخل البرنامج تحتاج معالج يدعم x86-64-v2.

## 1. نزّل البرنامج

ادخل على [آخر إصدار](https://github.com/HAKAMIQ/HakamiqChdTool.App/releases/latest) واختر ملف ZIP واحد:

| الملف | اختاره إذا |
| --- | --- |
| `HakamiqChdTool-vX.Y.Z-win-x64-self-contained.zip` | **لأغلب الناس.** حجمه أكبر، بس فيه .NET 10، فما تحتاج تثبّت شي ثاني. |
| `HakamiqChdTool-vX.Y.Z-win-x64-runtime-required.zip` | عندك Microsoft .NET 10 Desktop Runtime (x64) مثبّت وتبي تنزيل أصغر. |

## 2. تأكد من الملف (يُفضّل)

صفحة الإصدار تعرض كود SHA-256 جنب كل ملف ZIP. افتح PowerShell في مجلد التنزيلات واكتب (غيّر الاسم لاسم الملف اللي نزّلته):

</div>

```powershell
Get-FileHash .\HakamiqChdTool-v3.0.0-win-x64-self-contained.zip -Algorithm SHA256
```

<div dir="rtl">

إذا طلع الناتج نفس الكود اللي في صفحة الإصدار فالملف سليم. وإذا اختلف، احذفه ونزّله من جديد.

## 3. فك الضغط وشغّل

فك ضغط الملف في مكان عادي، مثل `C:\Apps\HakamiqChdTool`، واضغط مرتين على `HakamiqChdTool.exe`، وبتفتح لك هذي النافذة:

![CHD Tool أول تشغيل](https://raw.githubusercontent.com/wiki/HAKAMIQ/HakamiqChdTool.App/img-ar-01-main.png)

- لا تشغّله من داخل ملف ZIP، ولا من مجلد محمي مثل `C:\Program Files`.
- لو طلعت لك شاشة زرقاء من Windows مكتوب فيها "Windows protected your PC"، فهذا طبيعي لأن البرنامج غير موقّع رقمياً. إذا كان الكود في الخطوة 2 مطابق، اضغط **More info** ثم **Run anyway**.

وبس، ما فيه مثبّت.

<details>
<summary>وين يحفظ CHD Tool إعداداته؟ وكيف أحذفه؟</summary>

- الإعدادات والسجلات: `%LOCALAPPDATA%\HakamiqChdTool`

للحذف: احذف مجلد البرنامج، وتقدر تحذف `%LOCALAPPDATA%\HakamiqChdTool` بعد. ملفات CHD وصور الأقراص حقتك ما تنحفظ هناك أبداً.

</details>

---

التالي: **[البدء السريع ←](AR-Quick-Start)**

</div>
