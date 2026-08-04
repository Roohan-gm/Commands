# Expo and React Native Command Reference

A practical command reference for Expo projects that generate native Android and
iOS apps. Unless a section says otherwise, run every command from the project
root—the directory containing `package.json`.

## Quick reference

| Goal | Command |
| --- | --- |
| Start daily JavaScript/TypeScript development | `npx expo start` |
| Install an Expo-compatible package | `npx expo install PACKAGE_NAME` |
| Diagnose project and dependency problems | `npx expo-doctor@latest` |
| Inspect resolved app configuration | `npx expo config --type public` |
| Build and run Android locally | `npx expo run:android` |
| Build and run iOS locally | `npx expo run:ios` |
| Select a physical device or emulator/simulator | Add `--device` to either run command |
| Regenerate Android native files | `npx expo prebuild --clean --platform android` |
| Regenerate iOS native files | `npx expo prebuild --clean --platform ios` |
| Create an Android production build with EAS | `npx eas-cli@latest build --platform android --profile production` |
| Create an iOS production build with EAS | `npx eas-cli@latest build --platform ios --profile production` |

> **Important:** `prebuild --clean` deletes and recreates the selected native
> directory. Commit or back up intentional changes inside `android/` or `ios/`
> before running it. Prefer app configuration and Expo config plugins for native
> customizations that must survive regeneration.

## Prerequisites

- Install the project's dependencies. Use `npm ci` when the project has a
  committed `package-lock.json`; otherwise use `npm install`.
- For Android local builds, install Android Studio, a compatible JDK, and the
  Android SDK.
- For iOS local builds, use macOS with Xcode and CocoaPods installed.
- For EAS builds, use an Expo account and an `eas.json` build configuration.

Check the project before a build:

```sh
npx expo-doctor@latest
npx expo install --check
```

## Project inspection and packages

Use Expo's package installer so native packages match the project's Expo and
React Native versions:

```sh
# Install an Expo-compatible package version.
npx expo install PACKAGE_NAME

# Check all installed package versions.
npx expo install --check

# Fix packages that do not match the current Expo SDK recommendations.
# Review package.json and the lockfile after this changes dependencies.
npx expo install --fix
```

Inspect the resolved app configuration and installed CLI versions:

```sh
# List available npm scripts defined by the project.
npm run

# Show the public config used by the app at runtime.
npx expo config --type public

# Show the config used to generate native projects.
npx expo config --type prebuild

# Print tool versions when reporting a build issue.
npx expo --version
npx eas-cli@latest --version
```

## Daily development

### Start Metro

For normal JavaScript or TypeScript changes after the native app is installed:

```sh
npx expo start
```

Useful alternatives:

```sh
# Explicitly target an installed development build.
npx expo start --dev-client

# Clear Metro's transform cache when stale code or resolution errors persist.
npx expo start --clear

# Use a public tunnel when a physical device cannot reach the computer over LAN.
npx expo start --tunnel

# Restrict the dev server to this computer when using a simulator or USB setup.
npx expo start --localhost
```

Tunneling requires the Expo ngrok package (`npm install --global @expo/ngrok`)
and is slower and publicly reachable, so use it only when LAN or localhost
connectivity is the problem.

### Build and run locally

Expo's run commands generate the native directory when it is missing, compile
and install the app, and start Metro. A separate prebuild step is normally not
needed for the first build.

```sh
# Android emulator or currently available target.
npx expo run:android

# Choose a connected Android device or emulator.
npx expo run:android --device

# iOS Simulator.
npx expo run:ios

# Choose a connected iPhone or simulator.
npx expo run:ios --device
```

If Metro is already running in another terminal, Expo detects it automatically.
You can also make the behavior explicit:

```sh
npx expo run:android --no-bundler
npx expo run:ios --no-bundler
```

Rebuild the native app after adding a native dependency, changing a config
plugin, or changing native project configuration. JavaScript and TypeScript
edits normally require only `npx expo start`.

### Project checks

Run the checks that exist in the project's `package.json` before opening a pull
request. The exact script names are project-specific:

```sh
npm run lint
npm test
npm run typecheck
```

If one of these scripts is not defined, use `npm run` to see the available
scripts instead of adding a command that the project cannot run.

## Logs and device inspection

### Android

```sh
# Show connected devices and emulators.
adb devices

# Stream Android logs; stop with Ctrl-C.
adb logcat

# Show only common React Native and fatal Android entries.
adb logcat | rg 'ReactNativeJS|AndroidRuntime'

# Clear this app's local data and cache. Replace with the app's package ID.
adb shell pm clear ANDROID_PACKAGE_ID

# Remove the app entirely from the selected device.
adb uninstall ANDROID_PACKAGE_ID
```

Use `adb -s DEVICE_SERIAL ...` when multiple devices are connected.

### iOS Simulator

```sh
# List available simulators.
xcrun simctl list devices available

# Remove the app from the currently booted simulator.
xcrun simctl uninstall booted IOS_BUNDLE_IDENTIFIER
```

These reset commands remove app state; use them when testing first-launch or
migration behavior, not as a routine build step.

## Native project generation

Generate or update one native platform:

```sh
npx expo prebuild --platform android
npx expo prebuild --platform ios
```

For a reproducible regeneration, use the clean form after protecting any native
changes:

```sh
npx expo prebuild --clean --platform android
npx expo prebuild --clean --platform ios
```

Expo normally installs iOS pods during prebuild and run commands. If pods need
to be installed separately:

```sh
npx pod-install
```

If the generated Gradle wrapper is not executable:

```sh
chmod +x android/gradlew
```

## Android commands

### Devices and Android Studio

```sh
# List connected devices and running emulators.
adb devices

# Open this project's native Android directory.
open -a "Android Studio" android
```

When more than one Android target is connected, pass its serial number:

```sh
adb -s DEVICE_SERIAL install path/to/app.apk
```

### Gradle builds

These subshell commands can be pasted from the Expo project root and return to
that directory when finished:

```sh
# Debug APK: automatically signed for local testing.
(cd android && ./gradlew assembleDebug)

# Build and immediately install the debug variant.
(cd android && ./gradlew installDebug)

# Release APK: requires release signing configuration for distribution.
(cd android && ./gradlew assembleRelease)

# Release Android App Bundle for Google Play.
(cd android && ./gradlew bundleRelease)

# Install the release variant on a connected device, if it is signed.
(cd android && ./gradlew installRelease)
```

Typical output locations for a project without product flavors:

- Debug APK: `android/app/build/outputs/apk/debug/app-debug.apk`
- Release APK: `android/app/build/outputs/apk/release/app-release.apk`
- Release AAB: `android/app/build/outputs/bundle/release/app-release.aab`

### Test release behavior locally

```sh
npx expo run:android --variant release --device
```

For SDK 54 and later, this optimized debug variant improves iteration speed
while keeping debugging support:

```sh
npx expo run:android --variant debugOptimized
```

This is useful for finding release-only bugs, but Expo CLI does not
automatically sign this build for Play Store submission. Use a configured Gradle
release signing setup or EAS Build for distribution.

## iOS commands

```sh
# Open the generated iOS workspace/project in Xcode.
xed ios

# Test Release configuration locally.
npx expo run:ios --configuration Release

# Test Release configuration on a selected device.
npx expo run:ios --configuration Release --device

# Build a simulator app without installing it (useful for CI or sharing).
npx expo run:ios \
  --configuration Release \
  --device generic \
  --output ./build
```

The Release run command is for local testing and is not automatically signed for
App Store submission. Use EAS Build or an appropriately configured Xcode archive
workflow for distribution.

## Production builds with EAS

Configure EAS once per project:

```sh
npx eas-cli@latest login
npx eas-cli@latest build:configure
```

Build in the Expo cloud:

```sh
npx eas-cli@latest build --platform android --profile production
npx eas-cli@latest build --platform ios --profile production
```

Build and pass the completed binary to the matching EAS Submit profile:

```sh
npx eas-cli@latest build --platform android --profile production --auto-submit
npx eas-cli@latest build --platform ios --profile production --auto-submit
```

`--auto-submit` requires a configured submission profile. It uploads the build
for the configured testing/release track; it does not bypass Google Play or App
Store review.

Run the EAS build process on the local machine when diagnosing a cloud-build
failure:

```sh
npx eas-cli@latest build --platform android --profile production --local
npx eas-cli@latest build --platform ios --profile production --local
```

Submit a completed build interactively:

```sh
npx eas-cli@latest submit --platform android
npx eas-cli@latest submit --platform ios
```

Inspect build history, download an artifact, or manage signing credentials:

```sh
npx eas-cli@latest whoami
npx eas-cli@latest build:list
npx eas-cli@latest build:view BUILD_ID
npx eas-cli@latest build:download --platform android
npx eas-cli@latest credentials
```

`credentials` is interactive and can create, inspect, or sync signing
credentials. Never commit `credentials.json`, keystores, provisioning profiles,
or certificates.

## EAS Update (JavaScript-only updates)

Use this only when the project is configured with `expo-updates` and EAS Update.
OTA updates can ship JavaScript, styling, and assets; native dependencies and
native app configuration still require a new Android/iOS build.

Configure EAS Update once:

```sh
npx eas-cli@latest update:configure
```

Publish to a configured channel:

```sh
# For a preview build/channel.
npx eas-cli@latest update \
  --channel preview \
  --message "Describe the change" \
  --environment preview

# For a production build/channel, after testing the preview.
npx eas-cli@latest update \
  --channel production \
  --message "Describe the change" \
  --environment production
```

Inspect a published update:

```sh
npx eas-cli@latest update:view UPDATE_GROUP_ID
```

For SDK 55 and later, `--environment` is required. Verify the channel and
runtime version before publishing; an update is only compatible with builds
that match its runtime version.

## Android release keystore

Create a keystore interactively so passwords are not written into this file or
saved as command-line arguments:

```sh
mkdir -p keys
keytool -genkeypair -v \
  -storetype PKCS12 \
  -keystore keys/app-release.keystore \
  -alias app-release \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000
```

The command prompts for the passwords and certificate identity. Do not commit
the keystore or credentials. Keep an encrypted backup: losing the upload key can
block future app updates or require a Play Console key-reset process.

## Troubleshooting

Try the least invasive fix first and stop when the issue is resolved.

### 1. Validate the project

```sh
npx expo-doctor@latest
npx expo install --check
```

### 2. Clear Metro's cache

```sh
npx expo start --clear
```

### 3. Clear the native build cache through Expo

```sh
npx expo run:android --no-build-cache
npx expo run:ios --no-build-cache
```

### 4. Stop Gradle and clean Android build outputs

```sh
(cd android && ./gradlew --stop)
(cd android && ./gradlew clean)
```

### 5. Remove project-local Android build caches

This deletes only generated caches and build outputs inside the current project:

```sh
rm -rf android/.gradle android/build android/app/build android/app/.cxx
```

Then rebuild:

```sh
npx expo run:android
```

Avoid deleting the global `~/.gradle` directory as a routine fix; it forces all
projects to redownload dependencies and rarely addresses a project-specific
problem.

## Official references

- [Expo development workflow](https://docs.expo.dev/workflow/overview/)
- [Expo local app development](https://docs.expo.dev/guides/local-app-development/)
- [Expo CLI reference](https://docs.expo.dev/more/expo-cli/)
- [Expo Prebuild and Continuous Native Generation](https://docs.expo.dev/workflow/continuous-native-generation/)
- [EAS CLI reference](https://docs.expo.dev/eas/cli/)
- [EAS Update](https://docs.expo.dev/eas-update/getting-started/)
- [Expo app credentials](https://docs.expo.dev/app-signing/app-credentials/)
- [Android command-line builds](https://developer.android.com/build/building-cmdline)
- [Android Debug Bridge (`adb`)](https://developer.android.com/tools/adb)
