# TermTo

**An SSH and SFTP workspace with a local encrypted vault.**

Connect to your hosts, work in the terminal, and transfer files from one workspace. This repository is the public home for TermTo downloads, release notes, and preview feedback.

[Download Preview 1](https://github.com/dotnesia/TermTo-releases/releases/tag/v0.43.0-preview.1) · [All releases](https://github.com/dotnesia/TermTo-releases/releases) · [Report an issue](https://github.com/dotnesia/TermTo-releases/issues/new)

> **Preview channel:** These builds are available for testing. Compatibility checks and production distribution signing are still in progress. Keep encrypted backups of important vault data.

## Download

**Current preview: `v0.43.0-preview.1`** · Published December 11, 2026

| Platform | Package | Requirements |
| --- | --- | --- |
| Windows | [Download ZIP — x64][windows] | 64-bit Intel or AMD Windows PC |
| macOS | [Download ZIP — Apple Silicon][macos] | Apple Silicon Mac · macOS 12 or later |
| Android | [Download APK — ARM64][android] | ARM64 device · Android 7.0 / API 24 or later |

Only the architectures listed above are included in this preview. Intel Mac, Windows ARM64, Linux, and iOS packages are not included.

Download the named ZIP or APK from the table or the release's **Assets** list. GitHub's automatically generated **Source code** archives contain this download repository, not the application.

## Install and open

### Windows

1. Download the Windows ZIP and extract the **entire archive** into a new folder.
2. Open `termto_client.exe` from the extracted folder.
3. Keep the DLLs and `data` folder beside the executable. Required app-local Microsoft Visual C++ runtime DLLs are included.

The application is not Authenticode signed. Review any Windows security prompt before deciding whether to run it. Do not disable system security protections.

### macOS

1. Download and extract the Apple Silicon ZIP.
2. Copy `TermTo Preview.app` to Applications, or open it from the extracted folder.
3. Keep the preview app alongside your regular app rather than replacing it.

This build is ad-hoc signed and **not notarized**. macOS may block opening it by default. Review the package's origin and checksum, then follow [Apple's guidance for opening apps](https://support.apple.com/en-us/102445). Do not disable Gatekeeper.

### Android

1. Download the ARM64 APK to your device.
2. Open it and, if required, allow installation from the specific browser or file manager used for this download.
3. Install **TermTo Preview**, then remove that installation permission when finished.

The APK uses a dedicated preview signing certificate and the application ID `dev.termto.termto_client.preview`. It can coexist with the regular app; you do not need to uninstall the regular app.

## What’s new in this preview

Replacing a server or device at the same IP address is simpler. When its SSH key changes, the blocked connection shows the saved and new fingerprints with **Keep blocked** or **Replace key and reconnect**. Replacement requires independent fingerprint verification and your vault password; it never accepts a changed key automatically.

This preview reconnects through a fresh verified handshake after replacement. Read the [release notes][release] for scope and remaining validation limits.

## Preview data and updates

On Android, install over the previous preview to retain its data: the same application ID and signing certificate are used, with a higher version code. An upgrade from preview 0.42 with a synthetic vault was verified on an isolated emulator. For desktop ZIP updates, close the old app and extract the new package into a fresh folder.

Preview builds use a separate `preview-vault` directory. Regular vault data is not opened or imported automatically. Android and macOS also use separate preview application identifiers.

Keep encrypted backups before testing or updating. Preview storage isolation does not replace a backup. Read the notes for each new preview before installing it; do not assume that every preview supports downgrading vault data.

## Verify your download

Download [SHA256SUMS.txt][checksums] from the **same release** as your package. Compute the SHA-256 of the ZIP or APK you downloaded and compare it with the corresponding filename in that file.

**Windows · PowerShell**

```powershell
Get-FileHash .\TermTo-0.43.0-preview.1-windows-x64.zip -Algorithm SHA256
```

**macOS · Terminal**

```sh
shasum -a 256 TermTo-0.43.0-preview.1-macos-arm64.zip
```

**Linux · Terminal, for the Android APK**

```sh
sha256sum TermTo-0.43.0-preview.1-android-arm64.apk
```

The complete hash must match; letter case does not matter. If it differs, do not install that file. A checksum verifies file integrity; it does not replace platform code signing.

## What was verified

These are release-mode builds. Verification for this preview included:

- **Windows and macOS:** extracted-package checks, three native-library integration tests per desktop (including host-key replacement through real SSH), and application process startup.
- **Android:** APK signature and native-library alignment checks, installation and an in-place preview upgrade on an isolated ARM64 emulator, with successful unlock of a vault created by the previous preview.
- **Shared application:** 361 Flutter tests passed; static analysis passed.

Full desktop interaction, physical-device testing, clean-machine installation, and broader filesystem/server compatibility remain open. See the [release notes][release] and [BUILD_INFO.json][build-info] for the exact validation scope and signing information.

## Known preview limitations

- Windows folder downloads and resumable folder-upload sources currently require local fixed NTFS. Windows single-file resume remains disabled.
- Retained transfer receipts exist only in memory; recovery after an application restart is not implemented.
- Broader protocol, sync, and team functionality remains incomplete.

Preview availability does not imply production readiness or complete feature parity with other SSH clients.

## Feedback

[Open an issue](https://github.com/dotnesia/TermTo-releases/issues/new) with your preview version, operating system, device architecture, steps to reproduce, and expected versus actual behavior. Include a screenshot or a sanitized error message when useful.

**Never post private keys, passwords, tokens, vault files, or sensitive host details.** Check screenshots and logs before submitting them publicly.

## Release files

| File | Purpose |
| --- | --- |
| Platform ZIP / APK | Installable application package |
| [SHA256SUMS.txt][checksums] | SHA-256 checksums for the accompanying files |
| [BUILD_INFO.json][build-info] | Build revision, architectures, signing details, and validation scope |
| [THIRD_PARTY_NOTICES.txt][notices] | Third-party license notices |

Application source development is maintained separately. These packages are built manually; no CI workflow is configured.

[release]: https://github.com/dotnesia/TermTo-releases/releases/tag/v0.43.0-preview.1
[windows]: https://github.com/dotnesia/TermTo-releases/releases/download/v0.43.0-preview.1/TermTo-0.43.0-preview.1-windows-x64.zip
[macos]: https://github.com/dotnesia/TermTo-releases/releases/download/v0.43.0-preview.1/TermTo-0.43.0-preview.1-macos-arm64.zip
[android]: https://github.com/dotnesia/TermTo-releases/releases/download/v0.43.0-preview.1/TermTo-0.43.0-preview.1-android-arm64.apk
[checksums]: https://github.com/dotnesia/TermTo-releases/releases/download/v0.43.0-preview.1/SHA256SUMS.txt
[build-info]: https://github.com/dotnesia/TermTo-releases/releases/download/v0.43.0-preview.1/BUILD_INFO.json
[notices]: https://github.com/dotnesia/TermTo-releases/releases/download/v0.43.0-preview.1/THIRD_PARTY_NOTICES.txt
