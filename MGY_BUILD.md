# MGY ARM — build package notes

This tree is a branded Android wrapper build based on the supplied Primo ARM Miner source archive.
The application ID is `com.mgy.arm`; this is a separate app identity from `dev.primolab.miner`.

## Native libraries

`android/app/src/main/jniLibs/arm64-v8a/` contains the two ARM64 libraries extracted from the APK supplied by the project owner:

- `libprimo.so`
- `libc++_shared.so`

They were not rebuilt from the source tree in this package. The APK build script checks the native dependency closure with `readelf` and packages the staged shared libraries. The native binary's exact source revision/build provenance has not been independently verified; validate it on a test device before production deployment.

## GitHub Actions

The workflow `.github/workflows/build-apk.yml` runs on an ARM64 GitHub-hosted runner and uses the upstream project's documented Termux ARM64 container plus `android/build_apk_termux.sh`.

For a persistent release signature, add these repository Actions secrets:

- `MGY_KEYSTORE_BASE64`: base64-encoded JKS/PKCS12 keystore file
- `MGY_KEYSTORE_PASSWORD`: keystore/key password (the build script uses one password for both)
- `MGY_KEY_ALIAS`: key alias (optional; defaults to `mgy`)

Without a keystore secret, the build script falls back to its generated debug key. Debug-signed APKs are not suitable for seamless future updates and may not update an existing install. Keep a secure backup of the release keystore; losing it prevents signing compatible updates.

The workflow publishes the APK as the `mgy-arm-apk` Actions artifact. It does not publish a GitHub Release.

## Configuration and update status

The version JSON URL is recorded in `strings.xml` as `mgy_version_json_url`. This package does **not yet implement** the force-update network check/download/install flow. Likewise, the existing configuration screen remains in the source; the agreed locked Verus/LuckPool profile, fixed five-thread enforcement, per-install worker identity, and 5% battery policy require a separate code integration and on-device validation before describing the app as fully configured.

## License and notices

The upstream `LICENSE`, `NOTICE`, `PROVENANCE.md`, and `LICENSES/` files are retained. Do not remove upstream copyright/license notices. Review GPL-3.0-or-later distribution obligations before publishing binaries.
