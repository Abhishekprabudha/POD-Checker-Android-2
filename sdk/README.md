# POD Validator SDK AAR

Build the client-shareable Android archive with:

```bash
JAVA_HOME=/root/.local/share/mise/installs/java/17.0.2 gradle :sdk:assembleRelease
```

The generated file is:

```text
sdk/build/outputs/aar/sdk-release.aar
```

Rename or copy it to `sdk.aar` before sending it to the client if they require that exact filename.

The SDK module packages the reusable POD Validator Kotlin code, Android resources, bundled delivery assets, required permissions, and `MainActivity` declaration into the AAR. The activity is declared as non-exported so host applications can launch it explicitly while avoiding an extra launcher icon.
