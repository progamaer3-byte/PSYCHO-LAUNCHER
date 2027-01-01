PSYCHO LAUNCHER 0.1.7 — Java Engine Integration

Development branch

"engine-port-0.1.7"

Stable version

"main" — PSYCHO LAUNCHER 0.1.6

The stable branch must remain unchanged until the new engine is tested.

Project goal

Integrate a real Minecraft Java engine into the existing PSYCHO LAUNCHER Android application while preserving its black-and-red branding and Compose interface.

Engine foundation

Use Amethyst Android as the engine integration candidate.

Upstream repository:
https://github.com/AngelAuraMC/Amethyst-Android

Upstream branch:
"v3_openjdk"

This is a complete Android launcher project, not a standalone dependency. Its native libraries, runtime assets, Gradle modules and Git submodules must be included and configured correctly.

Development milestones

1. Import the upstream engine source and required submodules.
2. Review third-party licences and preserve copyright notices.
3. Configure Android Gradle Plugin, Gradle, Kotlin, SDK and NDK compatibility.
4. Build a debug APK using GitHub Actions.
5. Test launching vanilla Minecraft on a physical Android device.
6. Connect PSYCHO's interface to the engine.
7. Add version management, accounts, mod loaders, downloads, memory settings and touch controls.
8. Test compatibility before advertising supported versions.

Important

Do not copy upstream signing keys.
Do not modify the stable main branch.
Do not claim Java engine support until an actual Minecraft instance launches successfully.

Current status

Engine integration has not started. This document records the development plan only.
