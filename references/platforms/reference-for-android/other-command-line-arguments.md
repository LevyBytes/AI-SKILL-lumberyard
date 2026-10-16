# Reference for Android: Other command-line arguments

<a id="source-other-command-line-arguments"></a>

Some command-line arguments Android builds use stay out of any configuration file, either because they'd hold sensitive data or because they suit one-off use. A few others override settings that change less often.

`--android-sdk-version-override`
Overrides the Android SDK version used in the Java compilation. Takes effect only during configure.

`--android-ndk-platform-override`
Overrides the Android NDK platform version used in the native compilation. Takes effect only during configure.

`--dev-store-pass`
 The development keystore's password. Lumberyard ships a store whose password defaults to `Lumberyard`. The Development environment falls back on that default when this command-line argument is absent.

`--dev-key-pass`
 The development key's password. In its default key store, Lumberyard ships a self-signed key whose password is `Lumberyard`. The Development environment falls back on that default when this command-line argument is absent.

`--distro-store-pass`
The distribution keystore's password. This argument is required whenever you're using the Distribution environment.

`--distro-key-pass`
The distribution key's password. This argument is required whenever you're using the Distribution environment.

`--deploy-android-attempt-libs-only`
 Pushes only the native libraries that changed. When `deploy_android_executable` is on, it wins out if the executable was modified. The option is disregarded when `deploy_android_clean_device` is on. This argument works only when deploying to a rooted device.


Prerequisites: [owning command, object or section context](build-command-reference.md).
