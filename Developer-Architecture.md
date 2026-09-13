# Developer Architecture

This page summarizes the current architecture and development boundaries of Hakamiq CHD Tool.

Hakamiq CHD Tool is a Windows x64 WPF desktop application built with C# and .NET 10.

The application is an orchestration layer around tools such as chdman. Its main value is not implementing CHD encoding itself, but safely coordinating input classification, workflow planning, queue execution, progress, verification, extraction, cleanup, diagnostics, and release packaging.

## Current project direction

Hakamiq CHD Tool currently targets:

- Windows x64
- WPF
- C#
- .NET 10 LTS
- Local processing on the user's machine
- chdman for CHD operations

The current architecture does not target:

- Avalonia
- Web UI
- Cloud conversion
- Server-side conversion
- Android
- A C++ rewrite of the WPF application

Architecture changes should improve safety or maintainability without destabilizing working conversion, verification, extraction, or queue behavior.

## Normal workflow

A typical operation follows this general flow:

1. Add a file or folder.
2. Classify the input.
3. Validate source and path safety.
4. Determine the requested operation.
5. Plan output and temporary paths.
6. Prepare any required helper or external-tool step.
7. Execute the operation.
8. Track progress, cancellation, and errors.
9. Validate the expected result.
10. Perform controlled cleanup.
11. Report the final queue result.

The important architectural responsibility is not only knowing how to run an external tool, but also knowing when the operation must not run.

## Dependency direction

The intended high-level dependency direction is:

```text
Views
  ↓
ViewModels
  ↓
QueueRun / Core workflows
  ↓
Services
  ↓
External tools, storage, network, and local state