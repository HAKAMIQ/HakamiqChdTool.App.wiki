This page explains how Hakamiq CHD Tool end-user release packages are prepared.

The downloadable release package is different from the public source repository. It should contain only files required to run and legally distribute the application.

## Release packages

Hakamiq CHD Tool provides two Windows x64 packages:

### Self-contained — Recommended

`HakamiqChdTool-vX.Y.Z-win-x64-self-contained.zip`

Includes the required .NET 10 runtime.

No separate .NET installation is required.

### Runtime Required

`HakamiqChdTool-vX.Y.Z-win-x64-runtime-required.zip`

Smaller package.

Requires Microsoft .NET 10 Desktop Runtime x64.

## Expected contents

A release package may include:

- `HakamiqChdTool.exe`
- Required application libraries
- Required runtime files
- Localization and application resources
- Approved bundled tools
- Licenses and third-party notices
- Release documentation
- Release manifest and integrity information

The exact contents depend on the deployment type.

## Files that should not be included

End-user packages should not contain development-only files such as:

- `.git`
- `.github`
- Source `.cs` files
- Test projects
- CI workflows
- Build scripts
- `bin` or `obj` development output
- Temporary files
- Local user settings
- Debug or repository-only artifacts

## Publishing

Release packages are generated through the controlled release workflow rather than manually assembled from project folders.

The release process validates the source, builds and tests the application, produces both deployment packages, and verifies the final output before publication.

## Release verification

The release workflow includes checks such as:

- Version and release-tag validation
- Locked dependency restore
- Build and automated tests
- SBOM verification
- Reproducibility checks
- Package verification
- Security scanning
- Build provenance attestation

A required gate failure should stop the release.

## End-user use

Users should:

1. Download the appropriate ZIP.
2. Extract it to a normal local folder.
3. Run `HakamiqChdTool.exe`.

Users should not need to clone the repository, install development tools, or run build scripts.

A normal writable location such as:

`C:\Tools\HakamiqChdTool`

is recommended.

## Clean release rule

A valid release should look like a finished desktop application package, not a copy of the developer repository.

Hakamiq CHD Tool · Windows x64 WPF desktop application · Built for safe local CHD workflows.

HAKAMIQ © 2026