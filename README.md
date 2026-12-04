# badger-ota

Over-the-air JS bundle releases for the Badger app (react-native-ota-hot-update).

Managed by `fastlane ota` in the app repo — do not edit by hand.

- `update.json` — releases keyed by platform, then native build number
  (Android `versionCode`, iOS `CFBundleVersion`).
- Bundle zips are attached to GitHub Releases tagged `<platform>-<build>-v<version>`.
