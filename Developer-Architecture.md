# Developer Architecture

Hakamiq CHD Tool is a Windows x64 WPF desktop application built with C# and .NET 10.

The application coordinates safe local workflows for conversion, verification, extraction, input validation, queue execution, and external tools such as chdman.

## Current direction

The project currently targets:

- Windows x64
- WPF
- C#
- .NET 10 LTS
- Local processing

The current architecture does not target web, cloud conversion, server-side processing, Avalonia, or other operating systems.

## Main layers

### Views

WPF windows and dialogs are responsible for presentation and user interaction.

They should remain lightweight and should not contain conversion, parsing, or queue-processing logic.

### ViewModels

ViewModels manage screen state, commands, options, progress, and user-facing workflow state.

They coordinate application behavior without directly implementing low-level file or external-tool operations.

### Core/Input

`Core/Input` handles top-level input classification and intake safety.

Detection alone does not mean that an input is safe or supported for every operation.

### Core/Queue

`Core/Queue` contains queue state and queue-control rules.

Run, cancel, retry, skip, and result transitions should remain stable unless changed through a dedicated, tested update.

### Core/Workflow

`Core/Workflow` is the current application workflow layer.

It coordinates operation stages such as:

- Input preparation
- Output planning
- Conversion
- Verification
- Extraction
- Cleanup
- Final results

It is not currently treated as a pure domain layer.

### Services

`Services` contains concrete application behavior such as:

- File and path checks
- Conversion support
- Verification
- Extraction
- Archive handling
- Storage advisory
- Redump support
- External-tool execution
- Logging and diagnostics

## External tools

Hakamiq CHD Tool uses approved external tools for specific workflows, including:

- chdman
- 7-Zip
- CsoKit

External tools are treated as controlled dependencies and should be validated before use.

## Safety boundaries

User-selected files, paths, archive entries, and descriptor references are treated as untrusted input.

The application should reject unsafe or ambiguous input rather than guess.

CHD, CSO, archive, and descriptor workflows use validation before external processing begins.

## Queue results

Operations should end with a clear result such as:

- Success
- Failed
- Skipped
- Canceled

Cancellation is intentionally separate from failure.

## PS3 support

PS3 handling remains experimental.

PS3-specific detection and planning should remain separated from stable general-media workflows.

Detection does not imply full conversion support.

## Release architecture

End-user packages are produced through the controlled release workflow.

Release validation includes build, tests, dependency checks, package verification, security checks, and release-output validation.

Development files, CI files, source folders, and temporary build artifacts should not be included in end-user packages.

## Refactoring principle

Architecture changes should be incremental and test-covered.

Do not reorganize working code only to make the folder structure look cleaner.

Queue behavior, conversion defaults, and safety boundaries should not change as part of unrelated architecture cleanup.

## Design principle

Hakamiq CHD Tool should prefer predictable behavior, explicit boundaries, and safe refusal over risky automatic assumptions.

Hakamiq CHD Tool · Windows x64 WPF desktop application · Built for safe local CHD workflows.

HAKAMIQ © 2026