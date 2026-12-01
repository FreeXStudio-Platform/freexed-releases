# FreeXed release changes

## 2.0.0-beta.9 · December 1, 2026

- FRX It runs from Finder’s Quick Actions menu through a native extension bundled with FreeXed. Moving the app no longer leaves a shell workflow pointing at a missing worker. Upgrading retires the original launcher.
- Settings and error dialogs offer **Report a Bug**. Review the support email draft with the app version, macOS version, processing stage, counts and error details before sending.
- Verified on an Apple silicon Mac running macOS 27.2.1. Selecting a disposable ZIP in Finder removed quarantine while preserving its checksum, contents and a separate file attribute.
- This universal Mac download is ad-hoc signed and unnotarized. The release includes SHA-256 checksums, a CycloneDX SBOM and build provenance.

## 2.0.0-beta.8

- November 1, 2026. Fixed a file-picker failure when macOS updates access metadata between review and processing. The app continues to check the selected file’s identity and content modification time. Added a regression test for preservation of unrelated metadata.
- November 9, 2026. Published the universal, ad-hoc signed ZIP built on GitHub. The build strips local debug maps and symbols before signing. The release includes archive checksums, an SBOM and build provenance.
- November 28, 2026. Added the public privacy notice, safety acknowledgment, license references and release summary. The beta.8 binary is unchanged.
- November 28, 2026. Opened the FreeXStudio Bug Hunter and Contributor Rewards programme and listed areas not yet verified. The beta.8 binary is unchanged.
