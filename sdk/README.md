# POD Validator SDK AAR

Build the client-shareable Android archive and copy it to the repository root with:

```bash
JAVA_HOME=/root/.local/share/mise/installs/java/17.0.2 gradle :sdk:packageSdkAar
```

The generated client file will be:

```text
sdk.aar
```

The Android Gradle Plugin also writes the original release AAR to:

```text
sdk/build/outputs/aar/sdk-release.aar
```

Do not run `:app:assembleRelease` when you need the SDK; that task builds the application APK. Use `:sdk:packageSdkAar` for the shareable SDK AAR.

The SDK module packages the reusable POD Validator Kotlin code, Android resources, bundled delivery assets, required permissions, and `MainActivity` declaration into the AAR. The activity is declared as non-exported so host applications can launch it explicitly while avoiding an extra launcher icon.
