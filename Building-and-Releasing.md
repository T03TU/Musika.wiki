# Building and Releasing

This page covers source builds, Windows installers, and SignPath publishing.

[Home](Home) | [README](https://github.com/T03TU/Musika#readme) | [Smoke Test Checklist](Smoke-Test-Checklist)

## Development build

Musika requires Windows x64, Visual Studio 2022 with **Desktop development with C++**, CMake 3.22+, and Git.

The first configure downloads pinned JUCE 8.0.4 and Catch2 3.7.1.

```powershell
cmake -S . -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Debug
ctest --test-dir build -C Debug --output-on-failure
& .\build\Musika_artefacts\Debug\Musika.exe
```

### Optional ASIO

Local builds can enable ASIO with the Steinberg ASIO SDK:

```powershell
cmake -S . -B build -G "Visual Studio 17 2022" -A x64 `
  -DMUSIKA_ENABLE_ASIO=ON `
  "-DMUSIKA_ASIO_SDK_DIR=<path-to-asiosdk>\common"
```

Official GitHub releases currently build ASIO support off.

## Windows installer

Install NSIS or extract its portable ZIP. Run the build from the repository root:

```powershell
$nsis = 'C:\Program Files\NSIS\makensis.exe'
cmake -S . -B build -G "Visual Studio 17 2022" -A x64 `
  -DMUSIKA_BUILD_INSTALLER=ON `
  "-DMUSIKA_MAKENSIS=$nsis"
cmake --build build --config Release --target MusikaInstaller
Get-FileHash .\out\installer\Musika-<version>-Windows-x64-Setup.exe -Algorithm SHA256
```

The installer uses the Release app, Visual C++ redistributable DLLs, the Musika icon, and project version metadata. It installs for the current user under `%LOCALAPPDATA%\Programs\Musika` without administrator privileges.

## SignPath release pipeline

The `release-windows.yml` workflow can build, test, sign, verify, and publish the Windows installer.

Until SignPath Foundation approval and credentials are configured, `v*` tags and manual unsigned runs publish an unsigned installer plus SHA-256 checksum and generated release notes.

### SignPath setup

1. Install the SignPath GitHub App on `T03TU/Musika`.
2. Create a SignPath project; the workflow defaults to project slug `musika`.
3. Create a trusted CI submitter and API token.
4. Add artifact configurations:
   - `musika-binaries` for `Musika.exe` and `Uninstall.exe`
   - `musika-installer` for the setup executable
5. Create or identify the `release-signing` policy.

### GitHub configuration

Required secret:

| Name | Purpose |
| --- | --- |
| `SIGNPATH_API_TOKEN` | SignPath CI submitter API token |

Repository variables or secrets:

| Name | Default |
| --- | --- |
| `SIGNPATH_ORGANIZATION_ID` | Required |
| `SIGNPATH_PROJECT_SLUG` | `musika` |
| `SIGNPATH_SIGNING_POLICY_SLUG` | `release-signing` |
| `SIGNPATH_BINARIES_ARTIFACT_CONFIGURATION_SLUG` | `musika-binaries` |
| `SIGNPATH_INSTALLER_ARTIFACT_CONFIGURATION_SLUG` | `musika-installer` |
| `SIGNPATH_EXPECTED_SIGNER` | `SignPath Foundation` |
| `SIGNPATH_TIMEOUT_SECONDS` | `1800` |

### Release flow

1. Update `CMakeLists.txt` project version.
2. Update `CHANGELOG.md`.
3. Commit and push a `vX.Y.Z` tag, for example `v0.8.0`.
4. Approve signing requests if manual approval is enabled.
5. Verify all three executable signatures.
6. Publish the installer and `.sha256` file.

Manual workflow runs can set `sign_with_signpath: false` to validate unsigned packaging.

### SmartScreen

Submit a newly signed setup executable to Microsoft Security Intelligence File Submission as a software developer to accelerate reputation/build-hash clearing.
