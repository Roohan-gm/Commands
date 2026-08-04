# Expo & React Native Commands

A reusable command reference for developing, building, testing, signing, and
releasing Expo and React Native apps on Android and iOS.

## Start here

Read the complete guide:

**[EXPO_COMMAND_REFERENCE.md](EXPO_COMMAND_REFERENCE.md)**

The detailed guide assumes commands are run from the root of an Expo project —
the directory containing `package.json`. This repository stores documentation;
it is not itself an Expo app.

## What is included

- Daily Metro and local development workflows.
- Android and iOS native builds.
- Physical devices, emulators, simulators, logs, and troubleshooting.
- Gradle APK/AAB builds and Android signing.
- EAS Build, Submit, Update, Workflows, credentials, and environments.
- Preview builds, CI diagnostics, release recovery, fingerprints, and optional
  web deployment.

## Clone the reference

```sh
git clone https://github.com/Roohan-gm/Commands.git
cd Commands
```

Copy commands from the reference into your Expo project terminal. Review the
placeholders, such as `ANDROID_PACKAGE_ID`, `IOS_BUNDLE_IDENTIFIER`,
`DEVICE_SERIAL`, and `UPDATE_GROUP_ID`, before running them.

## Safety notes

- `npx expo prebuild --clean` deletes and recreates native project directories.
- Never commit keystores, signing certificates, credentials, or `.env` files.
- `--auto-submit` and `update:republish` can affect release users; verify the
  target profile, channel, and runtime version first.
- Commands that clear app data or delete build caches are intentionally marked
  in the detailed reference.

## Repository files

| File | Purpose |
| --- | --- |
| `EXPO_COMMAND_REFERENCE.md` | Complete command and troubleshooting guide |
| `.gitignore` | Excludes macOS metadata from the repository |

## Official documentation

- [Expo development workflow](https://docs.expo.dev/workflow/overview/)
- [Expo CLI](https://docs.expo.dev/more/expo-cli/)
- [EAS CLI](https://docs.expo.dev/eas/cli/)
- [EAS Build](https://docs.expo.dev/build/introduction/)
- [EAS Update](https://docs.expo.dev/eas-update/getting-started/)
- [EAS Workflows](https://docs.expo.dev/eas/workflows/get-started/)
