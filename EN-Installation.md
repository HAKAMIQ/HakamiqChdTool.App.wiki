# Installation

[العربية](AR-Installation) · Next: [Quick Start](EN-Quick-Start)

**You need:** Windows 10 or 11 (64-bit). The bundled `chdman` needs a processor with x86-64-v2 support.

## 1. Download

Go to the [latest release](https://github.com/HAKAMIQ/HakamiqChdTool.App/releases/latest) and pick one ZIP:

| File | Choose it if |
| --- | --- |
| `HakamiqChdTool-vX.Y.Z-win-x64-self-contained.zip` | **Most people.** Bigger, but includes .NET 10, so there's nothing else to install. |
| `HakamiqChdTool-vX.Y.Z-win-x64-runtime-required.zip` | You already have the Microsoft .NET 10 Desktop Runtime (x64) and want a smaller download. |

## 2. Check the file (recommended)

The release page shows a SHA-256 code next to each ZIP. Open PowerShell in your Downloads folder and run (change the name to the file you downloaded):

```powershell
Get-FileHash .\HakamiqChdTool-v3.0.0-win-x64-self-contained.zip -Algorithm SHA256
```

If the result matches the code on the release page, you're good. If it doesn't, delete the file and download it again.

## 3. Unzip and run

Unzip the folder to a normal place, for example `C:\Apps\HakamiqChdTool`, then double-click `HakamiqChdTool.exe`. This window opens:

![CHD Tool on first start](https://raw.githubusercontent.com/wiki/HAKAMIQ/HakamiqChdTool.App/img-en-01-main.png)

- Don't run it from inside the ZIP, or from a protected folder like `C:\Program Files`.
- If Windows shows a blue "Windows protected your PC" box: the app isn't code-signed, so this is expected. If the file check in step 2 matched, click **More info**, then **Run anyway**.

That's it: no installer.

<details>
<summary>Where does CHD Tool keep its settings? How do I remove it?</summary>

- Settings and logs: `%LOCALAPPDATA%\HakamiqChdTool`

To remove it, delete the app folder. You can also delete `%LOCALAPPDATA%\HakamiqChdTool`. Your CHD files and disc images are never stored there.

</details>

---

Next: **[Quick Start →](EN-Quick-Start)**
