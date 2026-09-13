# Release Packaging

This page explains how Hakamiq CHD Tool end-user release packages are prepared and what they are expected to contain.

It describes the downloadable Windows release packages, not the public source repository.

The GitHub repository contains source code, tests, scripts, workflows, documentation, and development assets that are not intended to be shipped directly to end users.

## Release goal

Hakamiq CHD Tool releases are distributed as clean Windows x64 desktop application packages.

A release package should contain only the files required to run, verify, document, or legally distribute the application and its bundled runtime dependencies.

It should not resemble a copy of the development repository.

## Release packages

A normal release produces two Windows x64 packages:

### Self-contained — Recommended

Includes the required .NET 10 runtime.

No separate .NET installation is required.

Package naming:

`HakamiqChdTool-vX.Y.Z-win-x64-self-contained.zip`

### Runtime Required

Smaller package.

Requires Microsoft .NET 10 Desktop Runtime x64.

Package naming:

`HakamiqChdTool-vX.Y.Z-win-x64-runtime-required.zip`

## Expected release contents

Depending on the deployment mode, an end-user package may contain:

- `HakamiqChdTool.exe`
- Required application assemblies
- Required .NET runtime files for the Self-contained package
- Required application resources
- Localization resources
- Bundled external tools required by supported workflows
- Tool licenses and third-party notices
- Application license
- Security documentation
- Release notes
- Release manifest
- SBOM and related release documentation where applicable

The exact file list may vary between releases and deployment modes.

## Bundled tools

Hakamiq CHD Tool may include approved bundled tools required by supported workflows, including components used for CHD, archive, and CSO operations.

Bundled tools are treated as release dependencies and are subject to integrity and release-policy checks.

Unapproved external tools should not appear in the final package.

## Files that should not be included

The downloadable end-user package should not contain development-only material such as:

- `.git`
- `.github`
- Source `.cs` files
- Project source folders
- Test projects
- CI workflow files
- Build scripts
- Developer-only scripts
- Debug symbols unless explicitly intended
- Temporary files
- Local user settings
- Repository metadata
- Unrelated archives
- Intermediate build output

## Build folders

Development folders such as:

```text
bin
obj