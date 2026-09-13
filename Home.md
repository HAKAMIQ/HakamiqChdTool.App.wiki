# Hakamiq CHD Tool

Hakamiq CHD Tool is a Windows x64 WPF desktop application for converting supported disc images to CHD, verifying existing CHD files, and extracting supported CHD media using a clean, user-focused workflow.

Current public release: **Hakamiq CHD Tool v1.4.0** for Windows x64.

## Download options

Latest release:

https://github.com/HAKAMIQ/HakamiqChdTool.App/releases/latest

Available packages:

- **Self-contained:** recommended package. Includes the required .NET 10 runtime and does not require a separate .NET installation.
- **Runtime Required:** smaller download. Requires Microsoft .NET 10 Desktop Runtime x64.

Users should extract the ZIP file and run `HakamiqChdTool.exe` from the extracted release folder.

Do not run files from `obj` or `bin`. These are build/development folders and are not end-user release folders.

## What this tool focuses on

Hakamiq CHD Tool is designed for safe local conversion and extraction, clear queue handling, readable validation results, and professional release packaging.

The application focuses on:

- CHD conversion workflow
- CHD verification and extraction
- Queue-based processing
- Output safety checks
- Cancel and failure separation
- Redump metadata display
- Redump V2 verification pipeline
- CSO and Redump verification behavior
- Storage and temperature advisory
- Arabic / English UI support
- RTL interface with LTR technical paths

## Supported direction

The project is WPF-only.

Avalonia, web UI, cloud conversion, and server-side conversion are not part of the current application direction.

## Notes about PS3

Sony PlayStation 3 support is experimental.

The tool may analyze and classify PS3-related inputs, but PS3 conversion behavior must remain conservative and safety-first.

## Release package

End-user releases should contain only the published application output.

Source files, repository scripts, CI folders, test files, and development artifacts are not part of the user release package.

## Documentation

Use this Wiki for:

- User Guide
- Installation
- Release
- Known Limitations
- Supported Formats
- PS3 Experimental Support
- Troubleshooting
- Release Packaging
- Developer Notes
- Developer Architecture

## Project identity

Hakamiq CHD Tool is part of the HAKAMIQ ecosystem for emulator-focused tools, media preparation, and clean Windows desktop utilities.

---

Hakamiq CHD Tool · Windows x64 WPF desktop application · Built for safe local CHD workflows.

HAKAMIQ © 2026