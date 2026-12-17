# Build a signed Kuro.tv APK with GitHub Actions

The workflow in `.github/workflows/android-apk.yml` runs from this repository without
publishing Kuro's source. It downloads the audited source ZIP and required owner inputs
from private Google Drive files to a temporary GitHub-hosted runner, builds and verifies
the APK, and uploads only the signed APK as a 14-day Actions artifact. The source tree,
Discord AAR, signing key, signing password, and Android/Rust toolchains are not stored in
this public repository.

The source ZIP is pinned to SHA-256
`7055d44eeba6b5855c9d68102d0b786af734625a57b18d7515e01067e760a947`. The workflow fails
if the downloaded archive differs.

## Toolchain installed by each run

- Eclipse Temurin JDK 17
- Android SDK Platform 35 and Build-Tools 35.0.1
- Android NDK 27.2.12479018 (r27c)
- Rust stable, `rustfmt`, and targets for arm64-v8a, armeabi-v7a, x86_64, and x86
- `cargo-ndk`

The workflow runs the Linux release script from the source archive. It checks Rust and
Java parser fixtures, the host JNI parity test, all four Android ABI libraries, APK
alignment, metadata, and signing. It does not publish a GitHub release.

## One-time GitHub and Drive setup

1. In a Google Cloud project, enable the Google Drive API and create a service account
   with no broad Drive role. Grant its email **Viewer** access only to these four files:
   - `Kuro-tv-1.6.0-Rust-Source-Phase4-Audited.zip`
   - `discord_partner_sdk.aar`
   - `Kuro-Anime-Signing-Key.p12`
   - `Kuro-Anime-Signing-Password.txt`
2. Add the service-account JSON key as the repository Actions secret
   `GOOGLE_DRIVE_SERVICE_ACCOUNT_JSON` (Settings → Secrets and variables → Actions →
   Secrets). Keep it private; do not add it to Git or paste it into chat.
3. Add these repository Actions variables (Settings → Secrets and variables → Actions →
   Variables) with the corresponding file IDs from Google Drive:
   - `KURO_SOURCE_ARCHIVE_FILE_ID`
   - `KURO_DISCORD_AAR_FILE_ID`
   - `KURO_SIGNING_KEY_FILE_ID`
   - `KURO_SIGNING_PASSWORD_FILE_ID`

The workflow requests a short-lived Drive **read-only** access token. It verifies the
source archive hash and ZIP integrity, checks the AAR archive, downloads the private
inputs to the runner's temporary directory, and removes them after the build. Do not make
the Drive files public. The AAR is too large for a GitHub Actions secret, so it is fetched
directly from Drive.

## Run the build

After the workflow and this file are merged into `main` and the secret/variables are
configured, open **Actions → Build signed Kuro.tv APK from private Drive source → Run
workflow**. A successful run uploads `Kuro-tv-1.6.0-signed-apk`; download it from that
run's Artifacts section. The artifact expires after 14 days. Changes to this workflow or
build guide on `main` also start a run. Updating a Drive file does not trigger a build;
use manual dispatch after updating the inputs.

The build verifies that the APK is signed and structurally valid. This does **not** prove
the signing certificate matches an already-installed or published release. Compare the
printed certificate SHA-256 with the intended release certificate before installing as
an update. Physical phone/TV QA is still required.

The workflow intentionally has no `pull_request` trigger because it accesses release
signing material; it runs only on trusted pushes to `main` and manual dispatch from `main`.
