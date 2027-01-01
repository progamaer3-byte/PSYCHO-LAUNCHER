# PSYCHO LAUNCHER

A native Android launcher interface for Minecraft Java Edition, with a black/red PSYCHO identity.

## Stage 1 status

This first source package creates the native Android app shell and its initial home dashboard.

**Not connected yet:** Minecraft Java runtime, account authentication, version installation, mod installation, renderer selection, cosmetics rendering, and game launching. The Play control is deliberately disabled until a real game engine is integrated.

## Build

The GitHub Actions workflow builds a debug APK using JDK 17, Gradle 8.9, and Android Gradle Plugin 8.7.3.

After a successful run, download the `PSYCHO-LAUNCHER-DEBUG-APK` artifact.

## Planned engine integration

The project is intended to integrate a compatible Android Minecraft Java launcher engine in a later stage. Amethyst-Android is being evaluated as the engine base. It is based on PojavLauncher and is licensed under LGPLv3. Any integration or redistribution must preserve its licence notices and comply with the applicable source-code sharing requirements.

Upstream project: https://github.com/AngelAuraMC/Amethyst-Android
