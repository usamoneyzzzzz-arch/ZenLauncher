# Zen Launcher

**Zen Launcher** is intended to be a custom Android launcher and gaming frontend for Minecraft Java Edition, with a clean, fast, customizable experience and no leftover legacy branding.

> **Project status:** this repository currently contains documentation only; there is no Android application or launcher implementation to build yet. The features below are the product requirements and implementation roadmap, not claims that those features already work.

## Product goals

- Use **Zen Launcher** consistently in the app name, launcher icons, notifications, menus, dialogs, logs, and user-facing text. Remove legacy names and branding from any imported code or assets.
- Establish a cohesive toxic-green-and-black visual system: near-black surfaces (`#090B0A`–`#121613`) with slime-green accents (`#39FF14`, `#5CFF24`, `#76FF03`). Keep text contrast and accessibility in mind.
- Support Minecraft Java Edition launching on Android, with clear setup, profile, account, game-version, and runtime status flows.
- Treat security, user consent, clear errors, and reliable builds as requirements—not optional polish.

## Feature roadmap

### 1. Android app foundation and branding

- Create the Android/Gradle application, package structure, manifest, resources, and build instructions.
- Apply Zen Launcher name, logo, icons, and green/black theme across the application and all APK variants.
- Remove inherited branding from source, resources, build metadata, dialogs, and game-facing text.
- Include `packaging/android/media/intro.mp4` as an optional custom intro. Do not rely on hardcoded checksums that reject legitimate user-provided media.
- Preserve wallpaper selection, UI opacity controls, and visual toggles where supported by the launcher architecture.

### 2. Launcher essentials

- Implement profile and account management with safe credential handling, profile switching, and skin previews where supported.
- Provide Minecraft version/runtime selection and a dependable launch flow, with useful progress, diagnostics, and actionable error messages.
- Add browsing and enable/disable management for mods, resource packs, and shaders, including validation and clear file locations.
- Support touch controls, configurable layouts and sensitivity, controller input, and reliable text entry/IME behavior.
- Capture readable crash reports and build/runtime diagnostics while avoiding sensitive account data in logs.

### 3. Local multiplayer and peer-to-peer sessions

- Add hosting and joining for supported local-network or direct peer-to-peer sessions.
- Show room membership, host/client roles, connection state, and latency when available. Provide explicit disconnect and reconnect actions.
- Request only the Android network and nearby-device permissions required by the chosen transport, at the point they are needed.
- Handle discovery, connection, timeout, and permission failures with clear messages. Document network limitations and do not imply that P2P bypasses Minecraft authentication or server rules.
- Test on supported Android versions and real devices; do not advertise internet-wide connectivity until a secure, reliable transport is implemented.

### 4. Update checks and notifications

- Check a configured release source (for example, GitHub Releases or a version manifest) and compare its version against the installed build.
- When a newer compatible APK exists, show an in-app prompt with version and release notes and offer a user-initiated download.
- Post a `New Update Available` system notification only when Android notification permission and channel requirements are met.
- Remember the last-notified version to prevent duplicate alerts. Validate update metadata and downloads, and never silently install an APK.

### 5. Packaging, audits, and release quality

- Build and verify standard release, public, debug (clearly identified as **Zen Launcher Debug**), and supported multi-ABI/universal APK variants.
- Keep signing keys and credentials out of the repository; use CI secrets for release signing and document local debug builds.
- Verify custom intro media and release/debug settings in `tests/test_android_release_audit.py`, `tools/check_android_release.py`, and `tools/android_build.py` as those files are introduced.
- Run build, audit, and relevant device tests before publishing artifacts. Upload APKs with clear variant and version names, and increment Android `versionCode` for each release.

## Suggested implementation order

1. Establish the Android project, build instructions, application identity, theme, and a smoke test.
2. Implement the core launcher flow, profiles, diagnostics, and resource management.
3. Add and test custom controls and intro media.
4. Design and validate the multiplayer transport and permission model before exposing host/join UI.
5. Add release metadata checks, notifications, and safe user-driven downloads.
6. Automate variant builds, audits, signing, and artifact publication in CI.

## Repository layout (target)

| Path | Purpose |
| :--- | :--- |
| `packaging/android/` | Android manifest, resources, icons, strings, Gradle configuration, and optional `media/intro.mp4` |
| `crates/` | Rust core, Android host/native integration, and launcher logic, if the selected implementation uses Rust |
| `tools/` | Android preparation/build scripts and release verification |
| `tests/` | Build, audit, and boundary tests |
| `.github/workflows/` | CI workflows for testing, building, signing, and packaging APKs |

These are target areas, not necessarily present in the current repository. The implementation should confirm the project architecture before adding language- or framework-specific components.

## Definition of done

- [ ] A documented Android project builds from a clean checkout.
- [ ] Zen Launcher name, logo, and branding are consistent across app surfaces and APK variants.
- [ ] The green/black theme is applied accessibly, including dialogs and controls.
- [ ] Optional `packaging/android/media/intro.mp4` is packaged and verified without a hardcoded checksum lock.
- [ ] Core Minecraft launch, profiles, add-on management, input, and diagnostics are implemented and tested.
- [ ] Multiplayer host/join and connection controls work on the documented supported network configurations.
- [ ] Update checks, in-app prompts, and notifications avoid duplicates and never silently install updates.
- [ ] Supported APK variants pass build and release audits; signing secrets remain outside source control.

## Contributing

Before implementing a roadmap item, document supported Android/API levels, Minecraft versions, account requirements, and any upstream components or licenses. Keep the README status accurate: mark a feature complete only after its implementation and tests are present.
