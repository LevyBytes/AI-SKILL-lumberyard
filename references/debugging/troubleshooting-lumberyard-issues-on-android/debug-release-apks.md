# Troubleshooting Lumberyard issues on Android: Debug release APKs

<a id="source-debug-release-apks"></a>

When you build for release, the debugging symbols get stripped out of the final executable. Whether you are diagnosing problems before release or chasing something a user reported in your Google Play Store release, the fix is identical. Android keys off special metadata attached to the APK to decide whether the Android debugger may connect to a release binary.

That behavior is governed through the Gradle build system. Refer to the Android Studio documentation on [enabling debugging] for build variants, plus [debugging pre-build APKs]. That documentation lays out the full instructions for pairing debug symbols from earlier builds with release APKs.


Prerequisites: [owning Troubleshooting Lumberyard issues on Android context](black-screen-when-launching-on-a-device.md).
